# Detection Matrix — `src/browser.js` 完整逻辑对照表

> **适用读者**：将 `browser.js` 作为公共库集成的接入方。
> **最后更新**：基于当前 `src/browser.js` 逐行审计，未做任何代码修改。

---

## 目录

1. [核心检测流程概览](#1-核心检测流程概览)
2. [浏览器检测矩阵（browser / browserVersion）](#2-浏览器检测矩阵browser--browserversion)
3. [操作系统检测矩阵（os / osVersion）](#3-操作系统检测矩阵os--osversion)
4. [已知 Bug 与不可信场景](#4-已知-bug-与不可信场景)
5. [特殊运行环境详解](#5-特殊运行环境详解)
6. [集成检查清单](#6-集成检查清单)

---

## 1. 核心检测流程概览

```
navigator.userAgent  ──► .toLowerCase() ──► ua
                                            │
          ┌─────────────────────────────────┘
          ▼
  ① 正则 /(opera|chrome|safari|firefox|msie|trident(?=\/))\/?\s*(\d+)/i
          │
          ├─ trident ──► 改写为 IE，版本取 rv:X
          ├─ Chrome ──► 二次检测 OPR|Edge
          │              ├─ OPR  → browser="Opera"  ⚠️ 版本字段有误
          │              └─ Edge → browser="Opera"  ⚠️ 名称/版本均误
          ├─ safari ──► 依赖 version/X 覆写版本号
          ├─ firefox ──► 直接取主版本号
          └─ 无匹配 ──► fallback navigator.appName + appVersion
          │
          ▼
  ② /version\/(\d+)/i → 覆写 browserVersion
          │
          ▼
  ③ boInfo.browser / boInfo.browserVersion 确定
          │
          ▼
  ④ clientStrings 数组顺序遍历 navigator.userAgent（原始大小写）
     先匹配的 wins（break）
          │
          ├─ Windows 系列 → os 统一为 "Windows"，osVersion 取子串
          ├─ Mac OS X     → 正则取 10.x.x
          ├─ Android      → 正则取 x.x.x
          ├─ iOS          → 从 navigator.appVersion 取（非 UA）
          └─ 其它         → osVersion 可能 undefined
          │
          ▼
  ⑤ boInfo.os / boInfo.osVersion 确定
```

**关键差异点**：浏览器检测使用 **小写化后的 ua**，操作系统检测使用 **原始 `navigator.userAgent`**（大小写敏感）。iOS 的 `osVersion` 从 `navigator.appVersion` 提取，而非 `userAgent`。

---

## 2. 浏览器检测矩阵（browser / browserVersion）

### 2.1 桌面浏览器

| 浏览器 | 典型 UA 关键片段 | 正则匹配路径 | `browser` | `browserVersion` | 可信度 |
|--------|-----------------|-------------|-----------|-----------------|--------|
| **Chrome** (桌面) | `Chrome/120` `Safari/537.36` | ① 匹配 `Chrome` → 无 OPR/Edge | `"Chrome"` | `"120"` (主版本号) | ✅ 可信 |
| **Chromium Edge** (v79+) | `Chrome/120` `Edg/120.0` | ① 匹配 `Chrome` → 二次检测 `\bEdge\/` 不匹配 `Edg` | `"Chrome"` | `"120"` (Chrome 版本) | ⚠️ 名称误判为 Chrome；版本号为 Chromium 版本，非 Edge 版本 |
| **旧版 Edge** (Legacy, ≤18) | `Chrome/64` `Edge/18` | ① 匹配 `Chrome` → 二次检测 `Edge/18` 命中 | `"Opera"` | `"Edge"` | ❌ 名称误判为 Opera；版本号为字符串 `"Edge"` 而非数字 |
| **Opera** (Blink) | `Chrome/120` `OPR/106` | ① 匹配 `Chrome` → 二次检测 `OPR/106` 命中 | `"Opera"` | `"OPR"` | ❌ 版本号是字符串 `"OPR"` 而非实际版本 `"106"`（代码 Bug） |
| **Safari** (macOS) | `Version/17.2` `Safari/605` | ① 匹配 `Safari` → `version/17` 覆写 | `"Safari"` | `"17"` | ✅ 可信（取主版本号） |
| **Firefox** (桌面) | `Firefox/121` | ① 匹配 `Firefox` | `"Firefox"` | `"121"` | ✅ 可信 |
| **IE 11** | `Trident/7.0; rv:11.0` | ① 匹配 `trident` → 改写 IE，`rv:11` | `"IE"` | `"11"` | ✅ 可信 |
| **IE 10 及以下** | `MSIE 10.0` | ① 匹配 `msie` | `"msie"` | `"10"` | ⚠️ 名称为小写 `"msie"`，非 `"IE"` |

### 2.2 移动浏览器

| 浏览器 | 典型 UA 关键片段 | `browser` | `browserVersion` | 可信度 |
|--------|-----------------|-----------|-----------------|--------|
| **Chrome for Android** | `Chrome/120` `Mobile Safari` | `"Chrome"` | `"120"` | ✅ 可信 |
| **Chrome for iOS** | `CriOS/120` `Safari/605` | ⚠️ 见下方分析 | — | ❌ 不可信 |
| **Safari for iOS** | `Version/17.2` `Mobile/15E148` `Safari/604` | `"Safari"` | `"17"` | ✅ 可信 |
| **Samsung Internet** | `SamsungBrowser/23.0` `Chrome/115` | `"Chrome"` | `"115"` | ⚠️ 名称为 Chrome，非 Samsung；版本为 Chromium 内核版本 |
| **Android 内置浏览器** (4.x) | `Android 4.4` `Version/4.0` `Safari/534` | `"Safari"` | `"4"` (来自 `version/4`) | ✅ 可信 |
| **Firefox for Android** | `Firefox/121` `Mobile` | `"Firefox"` | `"121"` | ✅ 可信 |
| **UC Browser** | `UCBrowser/15` `Chrome/90` | `"Chrome"` | `"90"` | ⚠️ 名称为 Chrome，UC 标识被忽略 |

### 2.3 Chrome for iOS (CriOS) 详细说明

iOS 上的 Chrome UA 使用 `CriOS/120` 而非 `Chrome/120`：

```
Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) ... CriOS/120 ... Safari/604.1
```

代码正则 `/(opera|chrome|safari|firefox|msie|trident(?=\/))\/?\s*(\d+)/i` 的执行：
1. `chrome` — UA 中没有 `Chrome/`（只有 `CriOS/`），**不匹配**
2. `safari` — 匹配 `Safari/604` → bsInfo = `["Safari", "604"]`
3. `version/17` 覆写 → browserVersion = `"17"`

**结果**：`{ browser: "Safari", browserVersion: "17" }` — 实际上是 Chrome，但被检测为 Safari。

---

## 3. 操作系统检测矩阵（os / osVersion）

### 3.1 检测顺序（先到先匹配）

`clientStrings` 数组按以下顺序遍历，**第一个匹配的项生效**：

```
 1. Windows 10       (Windows 10.0 | Windows NT 10.0)
 2. Windows 8.1      (Windows 8.1 | Windows NT 6.3)
 3. Windows 8        (Windows 8 | Windows NT 6.2)
 4. Windows 7        (Windows 7 | Windows NT 6.1)
 5. Windows Vista    (Windows NT 6.0)
 6. Windows Server 2003
 7. Windows XP
 8. Windows 2000
 9. Windows ME
10. Windows 98
11. Windows 95
12. Windows NT 4.0   ← 兜底规则，匹配 "Windows NT"
13. Windows CE
14. Windows 3.11
15. Android          ← ⚠️ 排在 iOS / Mac OS X 之前
16. Open BSD
17. Sun OS
18. Linux            ← 包含 X11
19. iOS              ← (iPhone|iPad|iPod)
20. Mac OS X         ← 包含 "Mac OS X"
21. Mac OS           ← (MacPPC|MacIntel|...)
22. QNX / UNIX / BeOS / OS/2
23. Search Bot
```

### 3.2 详细对照

| 实际 OS | 匹配规则 | `os` | `osVersion` | 可信度 |
|---------|---------|------|-------------|--------|
| **Windows 10** | #1 `Windows NT 10.0` | `"Windows"` | `"10"` | ⚠️ Windows 11 的 UA 也是 `Windows NT 10.0`，**无法区分 Win10/11** |
| **Windows 11** | #1 `Windows NT 10.0` | `"Windows"` | `"10"` | ❌ 误报为 Windows 10（微软未在 UA 中区分） |
| **Windows 7** | #4 `Windows NT 6.1` | `"Windows"` | `"7"` | ✅ 可信 |
| **Android** | #15 `Android` | `"Android"` | `"14"` 等 | ✅ 可信 |
| **iOS** (iPhone) | #19 `iPhone` | `"iOS"` | 从 `navigator.appVersion` 提取 | ⚠️ 依赖 `appVersion`，WebView 中可能异常 |
| **iOS** (iPad, iPadOS < 13) | #19 `iPad` | `"iOS"` | 同上 | ⚠️ 同上 |
| **iPadOS 13+** | #20 `Mac OS X` (iPad 请求桌面站点) | `"Mac OS X"` | 尝试从 UA 取 `10.x.x` | ❌ iPad 被误判为 Mac；且无 `10.x` 格式，可能 crash |
| **macOS** (Safari/Chrome) | #20 `Mac OS X` | `"Mac OS X"` | `"10_15_7"` 等 | ⚠️ osVersion 分隔符为 `_` 而非 `.`（代码未做转换） |
| **macOS** (老版本) | #21 `MacPPC/MacIntel` | `"Mac OS"` | `undefined` | ⚠️ 无 osVersion 提取逻辑 |
| **Linux** | #18 `Linux` | `"Linux"` | `undefined` | ⚠️ 无 osVersion 提取逻辑 |
| **微信 Android** | #15 `Android` | `"Android"` | `"10"` 等 | ✅ OS 检测不受微信影响 |
| **微信 iOS** | #19 `iPhone` | `"iOS"` | 从 `appVersion` 取 | ⚠️ 同 iOS WebView 风险 |

### 3.3 osVersion 格式不一致

| OS | osVersion 格式示例 | 说明 |
|----|-------------------|------|
| Windows | `"10"`, `"7"`, `"XP"` | 纯字符串 |
| Mac OS X | `"10_15_7"` | **下划线分隔**，来自 UA 原始格式 |
| Android | `"10"` 或 `"14.0"` | 点分隔，来自 UA |
| iOS | `"17.0.0"` | **点分隔**，代码手动拼接 `osVersion[1] + '.' + osVersion[2] + '.' + (osVersion[3] \| 0)` |

**接入方注意**：四个平台的 `osVersion` 分隔符不统一，做版本比较时必须先做格式归一化。

---

## 4. 已知 Bug 与不可信场景

### Bug 列表

| # | 位置 | 描述 | 影响范围 |
|---|------|------|---------|
| B1 | 第 25 行 | Opera 版本号赋值错误：`bsInfo[2] = tem[1]`，`tem[1]` 是 `"OPR"` 而非版本号。正确应为 `tem[2]` | 所有 Opera 浏览器 |
| B2 | 第 21-26 行 | 旧版 Edge（Legacy）被错误标记为 `browser: "Opera"`，版本号为字符串 `"Edge"` | Edge Legacy 用户（≤ Edge 18） |
| B3 | 第 21 行 | `\bEdge\/` 无法匹配 Chromium Edge 的 `Edg/`（缺少字母 `e`），Chromium Edge 被误判为 Chrome | 所有 Chromium Edge 用户（v79+） |
| B4 | 第 86 行 | `Mac OS X` 的 osVersion 正则为 `/Mac OS X (10[\.\_\d]+)/`，只匹配 `10.x` 开头的版本。macOS 11+ (Big Sur 起，UA 中为 `Mac OS X 11_x` 或 `Mac OS X 10_15_7`) 可能取到 `undefined` 导致 crash | macOS Big Sur (11.0) 及更高版本，取决于浏览器 UA 是否冻结版本号 |
| B5 | 第 94 行 | iOS 的 osVersion 从 `navigator.appVersion` 提取，正则 `/OS (\d+)_(\d+)_?(\d+)?/` 无 null-check。若 `appVersion` 中无匹配内容，`osVersion[1]` 抛出 `TypeError` | 部分 iOS WebView / WKWebView 环境 |
| B6 | 第 69-77 行 | `for...in` 遍历数组，若原型链被扩展（如 `Array.prototype.xxx`），可能导致意外匹配 | 使用了 polyfill 或修改了 Array.prototype 的项目 |
| B7 | — | 未检测 Chromium Edge 的 `Edg/` token，也未检测 `EdgA/`（Edge Android）、`EdgiOS/`（Edge iOS） | 所有 Edge 变体 |

### `browserVersion` 不可信场景汇总

| 场景 | `browserVersion` 值 | 原因 |
|------|---------------------|------|
| Opera (任何版本) | `"OPR"` | Bug B1，赋值了 token 名而非版本号 |
| Edge Legacy (≤18) | `"Edge"` | Bug B2，赋值了 token 名而非版本号 |
| iOS 上的 Chrome | Safari 的版本号 | CriOS 不被识别，fallback 到 Safari 检测路径 |
| iOS WebView (无 `Safari` token) | `navigator.appVersion` 字符串 | 浏览器正则无匹配，走 fallback |
| 微信内嵌 (iOS) | 取决于 WebView UA | 可能是 Safari 版本号或 appVersion fallback |
| 无匹配浏览器 | `navigator.appVersion` (完整字符串) | 所有分支都未命中时的兜底值 |

### `os` 误判场景汇总

| 实际环境 | 被误判为 | 原因 |
|----------|---------|------|
| Windows 11 | Windows 10 | 微软 UA 未区分 |
| iPadOS 13+（桌面模式） | Mac OS X | iPad 的 UA 不再包含 `iPad` token |
| Chrome for iOS | 运行在 iOS 但 browser=Safari | `CriOS` 不被识别 |
| 部分 Android 平板 | Linux | UA 不含 `Android`（如某些平板使用纯 Linux UA） |

---

## 5. 特殊运行环境详解

### 5.1 iOS WKWebView（App 内嵌浏览器）

**典型 UA（无 Safari token）：**
```
Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148
```

**检测结果：**
```json
{
  "browser": "Mozilla",           // navigator.appName fallback
  "browserVersion": "5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/...",
  "os": "iOS",
  "osVersion": "17.0.0"           // 如果 appVersion 包含 OS 17_0_x
}
```

**风险：**
- `browserVersion` 是完整的 `appVersion` 字符串，不是数字
- 如果宿主 App 修改了 `navigator.appVersion`，osVersion 正则可能无匹配 → **throw TypeError**（Bug B5）
- 部分 App 会追加自有标识（如 `MyApp/2.0`），不影响当前逻辑但也不被识别

**建议**：集成方在 iOS WebView 场景下，不应信任 `browser` 和 `browserVersion` 字段；`os` 和 `osVersion` 相对可靠但需 try-catch。

### 5.2 微信内置浏览器 (WeChat)

**Android 微信 UA：**
```
Mozilla/5.0 (Linux; Android 10; Pixel 3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0 Mobile Safari/537.36 MicroMessenger/8.0.43
```

**检测结果：**
```json
{
  "browser": "Chrome",
  "browserVersion": "116",
  "os": "Android",
  "osVersion": "10"
}
```

**iOS 微信 UA：**
```
Mozilla/5.0 (iPhone; CPU iPhone OS 17_0 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E148 MicroMessenger/8.0.43
```

**检测结果：**
```json
{
  "browser": "Mozilla",           // 无 Safari/CriOS token → fallback
  "browserVersion": "5.0 (iPhone; ...)",
  "os": "iOS",
  "osVersion": "17.0.0"
}
```

**结论**：
- Android 微信：结果基本可信（Chrome 内核版本正确）
- iOS 微信：`browser` 和 `browserVersion` **不可信**，与 iOS WebView 问题一致
- 两种环境均不识别 `MicroMessenger`，无法区分微信和普通浏览器

### 5.3 Chromium Edge (v79+)

**UA：**
```
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0 Safari/537.36 Edg/120.0
```

**检测路径**：
1. 正则匹配 `Chrome/120` → bsInfo = `["Chrome", "120"]`
2. 二次检测 `\b(OPR|Edge)\/(\d+)` → 正则寻找 `"Edge/"`，但 UA 中是 `"Edg/"` → **不匹配**
3. 结果：`{ browser: "Chrome", browserVersion: "120" }`

**结论**：Chromium Edge 被静默误判为 Chrome。版本号（Chromium 内核版本）恰好正确，但 `browser` 名称错误。

### 5.4 Android 内置浏览器（Android 4.x Browser）

**UA：**
```
Mozilla/5.0 (Linux; Android 4.4.2; Nexus 5) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/30.0 Mobile Safari/537.36
```

**检测结果：**
```json
{
  "browser": "Chrome",
  "browserVersion": "30",         // Chrome 内核版本，非 "Browser" 版本
  "os": "Android",
  "osVersion": "4.4.2"
}
```

**注意**：`version/4` 覆写逻辑（第 30-31 行）会将 browserVersion 改为 `"4"`，但前提是正则在 bsInfo 匹配阶段先匹配到了 `Chrome`，然后 `version/4` 覆写了版本号。所以最终 `browserVersion = "4"`。

### 5.5 iPadOS 13+ 桌面模式

从 iPadOS 13 起，Safari 默认请求桌面站点，UA 变为：
```
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_4) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/15.4 Safari/605.1.15
```

**检测结果：**
```json
{
  "browser": "Safari",
  "browserVersion": "15",
  "os": "Mac OS X",
  "osVersion": "10_15_4"           // 实际是 iPad 运行 iPadOS 15.4
}
```

**结论**：iPad 被完全误判为 Mac，且 `osVersion` 取到的也是伪造值。此场景无法仅凭 UA 区分。

---

## 6. 集成检查清单

接入方在上线前，请逐项确认：

### A. 基础集成

- [ ] `<script>` 标签在需要检测的页面中正确引入，且在 `boInfo` 使用之前完成加载
- [ ] 不依赖 `boInfo` 中 README 示例的精确格式（README 中 `"os": "Mac"` 与实际输出 `"Mac OS X"` 不一致）
- [ ] 对 `boInfo` 的所有字段做 **null / undefined 检查**，尤其是 `osVersion`

### B. 浏览器版本比较

- [ ] `browserVersion` 是 **字符串**，不是数字。做版本比较前必须转换：`parseInt(boInfo.browserVersion, 10)`
- [ ] **不要**对以下浏览器做精确版本判断（值不可信）：
  - Opera → 值恒为 `"OPR"`
  - Edge Legacy → 值恒为 `"Edge"`
  - iOS WebView / 微信 iOS → 值为 appVersion 完整字符串
- [ ] 如需区分 Chrome 和 Chromium Edge，请在业务层额外检测 `navigator.userAgent` 中的 `Edg/` token
- [ ] 如需识别微信环境，请自行检测 `MicroMessenger` token

### C. 操作系统版本比较

- [ ] **osVersion 格式不统一**，比较前须归一化：
  - Windows: `"10"`, `"7"`, `"XP"` — 纯字符串
  - Mac OS X: `"10_15_7"` — 下划线分隔
  - Android: `"14.0"` — 点分隔
  - iOS: `"17.0.0"` — 点分隔（代码已转换）
- [ ] **不要**信任 Windows 11 的 `osVersion`（始终返回 `"10"`）
- [ ] **不要**信任 iPadOS 13+ 的 `os`（返回 `"Mac OS X"`）
- [ ] macOS 11+ 环境下，`osVersion` 可能因正则不匹配而为 `undefined`，甚至 **抛出异常**（Bug B4）

### D. 异常防护

- [ ] 用 `try-catch` 包裹 `boInfo` 的首次读取，防止 Bug B4/B5 导致页面白屏
- [ ] 如果项目使用了 `Array.prototype` polyfill，注意 Bug B6（`for...in` 遍历风险）
- [ ] 在 iOS WebView 环境中，考虑对 `navigator.appVersion` 做预检

### E. 自测矩阵

请在以下环境中实际运行，并对比 `boInfo` 输出：

| 优先级 | 测试环境 | 关注点 |
|--------|---------|--------|
| P0 | iOS WKWebView（宿主 App） | browser/browserVersion 是否为 fallback 值；osVersion 是否 throw |
| P0 | 微信 iOS | 同 WKWebView |
| P0 | 微信 Android | browser 是否为 Chrome |
| P1 | Chromium Edge (Win10/11) | browser 为 `"Chrome"` 而非 `"Edge"` |
| P1 | Opera 桌面版 | browserVersion 为 `"OPR"` |
| P1 | iPadOS 13+ Safari | os 为 `"Mac OS X"` |
| P1 | macOS 11+ (Big Sur/Ventura) | osVersion 是否正常（不 crash） |
| P2 | Chrome for iOS | browser 为 `"Safari"` |
| P2 | Samsung Internet | browser 为 `"Chrome"` |
| P2 | Windows 11 | osVersion 为 `"10"` |
| P2 | Android 4.x 内置浏览器 | browserVersion 被 `version/X` 覆写 |

### F. 推荐封装

建议在业务层对 `boInfo` 做一层安全包装：

```javascript
// 安全读取 boInfo，带异常防护
function getSafeBrowserInfo() {
    try {
        var info = window.boInfo || {};
        return {
            browser: info.browser || 'Unknown',
            browserVersion: info.browserVersion || 'Unknown',
            os: info.os || 'Unknown',
            osVersion: info.osVersion || 'Unknown',
            // 标记不可信字段
            _warnings: {
                browserVersionUnreliable: (info.browserVersion === 'OPR' ||
                    info.browserVersion === 'Edge' ||
                    typeof info.browserVersion === 'string' && info.browserVersion.length > 10),
                osVersionUnreliable: (info.os === 'Mac OS X' && !info.osVersion)
            }
        };
    } catch (e) {
        return { browser: 'Unknown', browserVersion: 'Unknown',
                 os: 'Unknown', osVersion: 'Unknown', _warnings: { error: e.message } };
    }
}
```

---

> **文档维护说明**：本文档基于 `src/browser.js` 的当前代码静态分析生成。若 `browser.js` 逻辑变更，须同步更新本矩阵。
