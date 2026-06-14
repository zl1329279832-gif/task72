# DETECTION_MATRIX — `browser.js` 检测结果对照表

> 基于 `src/browser.js` 实际代码逻辑整理，帮助接入方理解各环境下 `window.boInfo` 的真实输出。

---

## 目录

1. [boInfo 字段说明](#1-boinfo-字段说明)
2. [浏览器检测对照表](#2-浏览器检测对照表)
3. [操作系统检测对照表](#3-操作系统检测对照表)
4. [已知问题与不可信场景](#4-已知问题与不可信场景)
5. [集成检查清单](#5-集成检查清单)

---

## 1. boInfo 字段说明

| 字段 | 类型 | 示例 | 说明 |
|------|------|------|------|
| `browser` | string | `'chrome'` | 浏览器名称，通常为**小写** |
| `browserVersion` | string | `'91'` | 主版本号（仅整数部分） |
| `os` | string | `'Windows'` | 操作系统名称 |
| `osVersion` | string | `'10'` | 操作系统版本 |

---

## 2. 浏览器检测对照表

### 2.1 检测流程概述

```
UA (lowercased)
  │
  ├─ 正则匹配 /(opera|chrome|safari|firefox|msie|trident)\/?\s*(\d+)/i
  │   │
  │   ├─ 命中 trident → browser='IE', 从 rv: 提取版本
  │   │
  │   ├─ 命中 chrome → 尝试 OPR/Edge 覆盖 (⚠️ 存在 bug，见 2.2)
  │   │
  │   └─ 命中其他 → 直接使用匹配结果
  │
  ├─ 未命中 → 回退到 navigator.appName / navigator.appVersion
  │
  └─ 最后：若 UA 含 version/(\d+)，用该值覆盖 browserVersion
```

### 2.2 各浏览器检测结果

> **关键说明**：代码将 UA 转为小写后做匹配（第 7 行 `ua = navigator.userAgent.toLowerCase()`），因此 `browser` 字段值通常为小写。但 IE 分支显式赋值 `'IE'`（大写），属于不一致行为。

| 环境 | UA 特征（关键片段） | `browser` | `browserVersion` | 可信度 | 备注 |
|------|---------------------|-----------|-------------------|--------|------|
| **Chrome (桌面)** | `Chrome/91 ... Safari/537` | `'chrome'` | `'91'` | 可信 | 初始正则直接匹配 |
| **Firefox (桌面)** | `Firefox/89` | `'firefox'` | `'89'` | 可信 | |
| **Safari (桌面)** | `Version/14.1 Safari/605` | `'safari'` | `'14'` | 可信 | 初始匹配到 `safari/605`，随后被 `Version/14` 覆盖 |
| **IE 11** | `Trident/7.0; rv:11.0` | `'IE'` | `'11'` | 可信 | 显式处理，注意大小写为 `'IE'` |
| **IE 9/10** | `MSIE 10.0` | `'msie'` | `'10'` | 可信 | 走初始正则匹配 |
| **Edge (EdgeHTML, 旧版)** | `Chrome/58 ... Edge/16` | `'chrome'` | `'58'` | **不可信** | 见下方 bug 说明 |
| **Edge (Chromium, 新版)** | `Chrome/91 ... Edg/91` | `'chrome'` | `'91'` | **部分可信** | 无法区分 Chrome 与 Edge；版本号恰好一致时数值本身可信 |
| **Opera (Chromium, 新版)** | `Chrome/91 ... OPR/77` | `'chrome'` | `'91'` | **不可信** | 实际是 Opera，版本号是 Chrome 的而非 Opera 的 |
| **Opera (Presto, 旧版)** | `Opera/9.80 Version/12` | `'opera'` | `'12'` | 可信 | 初始正则匹配 `opera`，Version/ 覆盖版本 |
| **iOS Safari** | `Version/14.0 ... Safari/604` | `'safari'` | `'14'` | 可信 | 与桌面 Safari 逻辑一致 |
| **iOS WKWebView** | `Mobile/18A373`（无 Safari 标记） | `'Netscape'`* | 整段 appVersion 字符串* | **不可信** | 回退到 navigator.appName/appVersion |
| **iOS UIWebView** | `Mobile/xxx`（无 Safari 标记） | `'Netscape'`* | 整段 appVersion 字符串* | **不可信** | 同上 |
| **微信内置 (iOS)** | `... Safari/604 ... MicroMessenger/8.0` | `'safari'` | `'604'` 或被 Version/ 覆盖 | **不可信** | browser 报告为 safari，无法识别微信 |
| **微信内置 (Android)** | `... Chrome/78 ... MicroMessenger/8.0` | `'chrome'` | `'78'` | **不可信** | browser 报告为 chrome，无法识别微信；版本号是内嵌 Chrome 内核版本 |
| **Android 原生浏览器** | `Version/4.0 Mobile Safari/534` | `'safari'` | `'4'` | **不可信** | 实际不是 Safari；Version/ 覆盖了 WebKit 版本 |
| **Samsung Browser** | `Chrome/91 ... SamsungBrowser/14` | `'chrome'` | `'91'` | **不可信** | 无法识别三星浏览器 |
| **UC Browser** | `Chrome/xx ... UCBrowser/13` | `'chrome'` | Chrome 版本号 | **不可信** | 无法识别 UC |
| **QQ 浏览器** | `Chrome/xx ... QQBrowser/10` | `'chrome'` | Chrome 版本号 | **不可信** | 无法识别 QQ 浏览器 |

> \* `navigator.appName` 在现代浏览器/WebView 中通常返回 `'Netscape'`，`navigator.appVersion` 返回完整的版本与平台信息字符串。

### 2.3 Edge/Opera 检测 bug 详解

代码第 20-27 行意图检测 Edge 和 Opera，但存在**两个独立 bug** 导致该分支永远不会生效：

**Bug 1 — 大小写不匹配（第 20 行）**

```js
var ua = navigator.userAgent.toLowerCase();  // ua 全小写
var bsInfo = ua.match(/(opera|chrome|...)\/?\s*(\d+)/i) || [];
// bsInfo[1] = 'chrome'（小写，因为 ua 已小写）

if (bsInfo[1] === 'Chrome') {  // 'chrome' === 'Chrome' → false，永不成立
```

由于 `ua` 在第 7 行已被转为小写，正则捕获到的始终是 `'chrome'`（小写）。第 20 行用严格等于（`===`）与大写 `'Chrome'` 比较，条件永远为 `false`。

**Bug 2 — 内层正则大小写（第 21 行）**

```js
tem = ua.match(/\b(OPR|Edge)\/(\d+)/);  // 无 /i 标志，在小写 ua 中搜索大写 OPR/Edge
```

即使 Bug 1 被修复，此正则在小写化的 `ua` 中搜索大写的 `OPR` 和 `Edge`，也永远不会匹配。

**Bug 3 — 版本号取值错误（第 25 行）**

```js
bsInfo[2] = tem[1] || '';  // tem[1] 是浏览器名 ('OPR'/'Edge')，不是版本号 tem[2]
```

即使前两个 bug 都被修复，这里把浏览器名称赋给了版本号字段。正确应该用 `tem[2]`。

**最终结果**：Edge 和 Opera（Chromium 版）**均被报告为 `chrome`**，版本号为 Chrome 内核的版本号。

---

## 3. 操作系统检测对照表

### 3.1 检测流程概述

```
navigator.userAgent（原始大小写，非小写化）
  │
  ├─ 按 clientStrings 数组顺序逐一匹配正则，首个命中即确定 os
  │
  ├─ 若 os 含 'Windows' → 提取 Windows 版本号
  │
  └─ switch(os) 提取特定平台的 osVersion:
      ├─ 'Mac OS X'  → /Mac OS X (10[\.\_\d]+)/
      ├─ 'Android'   → /Android ([\.\_\d]+)/
      └─ 'iOS'       → /OS (\d+)_(\d+)_?(\d+)?/（来自 navigator.appVersion）
```

### 3.2 各系统检测结果

| 环境 | UA 特征 | `os` | `osVersion` | 可信度 | 备注 |
|------|---------|------|-------------|--------|------|
| **Windows 10** | `Windows NT 10.0` | `'Windows'` | `'10'` | 可信 | |
| **Windows 11** | `Windows NT 10.0`（与 Win10 相同） | `'Windows'` | `'10'` | **误判** | Win 11 的 UA 与 Win 10 完全相同，**无法区分** |
| **Windows 8.1** | `Windows NT 6.3` | `'Windows'` | `'8.1'` | 可信 | |
| **Windows 8** | `Windows NT 6.2` | `'Windows'` | `'8'` | 可信 | |
| **Windows 7** | `Windows NT 6.1` | `'Windows'` | `'7'` | 可信 | |
| **macOS 10.x** | `Mac OS X 10_15_7` | `'Mac OS X'` | `'10_15_7'` | 可信 | 版本分隔符为 `_` 而非 `.` |
| **macOS 11+ (Big Sur 及以上)** | `Mac OS X 10_15_7`（UA 已冻结） | `'Mac OS X'` | `'10_15_7'` | **不可信** | 浏览器将 UA 中的 macOS 版本冻结在 10_15_7，实际版本更高 |
| **macOS 11+（若 UA 未冻结）** | `Mac OS X 11_0` | **崩溃** | **崩溃** | **崩溃** | 版本正则 `/Mac OS X (10[\.\_\d]+)/` 只匹配 `10` 开头，匹配失败后对 `null` 取 `[1]` 导致 TypeError |
| **Android** | `Linux; Android 11` | `'Android'` | `'11'` | 可信 | clientStrings 中 Android 排在 Linux 之前，优先匹配 |
| **iOS (iPhone)** | `iPhone; CPU iPhone OS 14_0` | `'iOS'` | `'14.0.0'` | 可信 | 版本从 `navigator.appVersion` 提取 |
| **iOS (iPad, < iPadOS 13)** | `iPad; CPU OS 12_0` | `'iOS'` | `'12.0.0'` | 可信 | |
| **iPadOS 13+** | `Macintosh; Intel Mac OS X 10_15`（桌面级 UA） | `'Mac OS X'` | `'10_15_x'` | **误判** | iPadOS 13 起默认发送桌面 UA，正则找不到 iPad/iPhone/iPod，**被误判为 Mac** |
| **ChromeOS** | `CrOS x86_64 ... X11` | `'Linux'` | `undefined` | **误判** | 无 ChromeOS 条目，被 `X11` 匹配为 Linux |
| **HarmonyOS** | 类 Android UA | `'Android'` | Android 版本号 | **误判** | 鸿蒙 UA 兼容 Android 格式 |
| **Linux 桌面** | `X11; Linux x86_64` | `'Linux'` | `undefined` | 可信 | 无版本提取逻辑，osVersion 为 undefined |
| **Search Bot** | `Googlebot/2.1` | `'Search Bot'` | `undefined` | 可信 | 无版本提取逻辑 |

### 3.3 clientStrings 匹配顺序（影响结果）

数组按以下顺序匹配，**第一个命中即停止**：

```
Windows 10 → Windows 8.1 → ... → Windows 3.11
→ Android
→ Open BSD → Sun OS
→ Linux（含 X11）
→ iOS（iPhone|iPad|iPod）
→ Mac OS X
→ Mac OS
→ QNX → UNIX → BeOS → OS/2
→ Search Bot
```

关键顺序依赖：
- `Android` 在 `Linux` **之前**：Android UA 含 `Linux` 关键词，若顺序颠倒会被误判为 Linux
- `iOS` 在 `Mac OS X` **之前**：iOS UA 可能含 Mac 关键词，若顺序颠倒会被误判为 Mac
- `Mac OS X` 在 `Mac OS` **之前**：Mac OS X 的 UA 也会命中 `Mac OS` 的宽泛正则

### 3.4 osVersion 提取方式差异

| OS | 版本提取源 | 正则 | 潜在崩溃风险 |
|----|-----------|------|-------------|
| Windows | 从已识别的 `os` 字符串中提取 | `/Windows (.*)/` | 无（匹配必然成功） |
| Mac OS X | `navigator.userAgent` | `/Mac OS X (10[\.\_\d]+)/` | **有**：macOS 11+ 若版本未冻结则匹配失败，`null[1]` 抛 TypeError |
| Android | `navigator.userAgent` | `/Android ([\.\_\d]+)/` | **有**：极少数自定义 UA 不含版本号时 |
| iOS | `navigator.appVersion` | `/OS (\d+)_(\d+)_?(\d+)?/` | **有**：自定义 WebView 的 appVersion 格式异常时 |
| Linux / 其他 | 不提取 | — | 无，`osVersion` 为 `undefined` |

---

## 4. 已知问题与不可信场景

### 4.1 `browser` 不可信的场景

| 场景 | 实际浏览器 | 报告的 `browser` | 原因 |
|------|-----------|-----------------|------|
| Edge (所有版本) | Edge | `'chrome'` | Edge/Opera 检测分支为死代码（bug） |
| Opera (Chromium 版) | Opera | `'chrome'` | 同上 |
| iOS WKWebView | WebView | `'Netscape'` | UA 中无 Safari 标记，回退到 navigator.appName |
| Android 原生浏览器 | Android Browser | `'safari'` | UA 包含 Safari 标记 |
| 微信内置浏览器 | 微信 | `'safari'` 或 `'chrome'` | 无 MicroMessenger 识别逻辑 |
| Samsung/UC/QQ 浏览器 | 各自品牌 | `'chrome'` | 均基于 Chromium，UA 含 Chrome 标记 |

### 4.2 `browserVersion` 不可信的场景

| 场景 | `browserVersion` 的值 | 原因 |
|------|----------------------|------|
| iOS WKWebView / UIWebView | 整段 `navigator.appVersion` 字符串（如 `"5.0 (iPhone; CPU iPhone OS 14_0 like Mac OS X)..."`) | 无浏览器标记命中，回退到 appVersion |
| Opera (Chromium 版) | Chrome 内核版本而非 Opera 版本 | Edge/Opera 检测失效 |
| Android 原生浏览器 | `'4'`（`Version/4.0` 覆盖） | Version/ 覆盖逻辑的副作用 |
| 微信 iOS（无 Version/ 标记时） | WebKit build 号（如 `'604'`） | 匹配到 `Safari/604` 而非实际版本 |

### 4.3 `os` 误判的场景

| 场景 | 实际 OS | 报告的 `os` | 原因 |
|------|---------|------------|------|
| iPadOS 13+ | iPadOS | `'Mac OS X'` | 桌面级 UA 不含 iPad 关键词 |
| Windows 11 | Windows 11 | `'Windows'`（osVersion `'10'`） | UA 中 NT 版本号与 Win10 相同 |
| ChromeOS | ChromeOS | `'Linux'` | clientStrings 中无 ChromeOS 条目 |
| HarmonyOS (鸿蒙) | HarmonyOS | `'Android'` | UA 兼容 Android 格式 |

### 4.4 `osVersion` 不可信/异常的场景

| 场景 | `osVersion` 的值 | 原因 |
|------|------------------|------|
| macOS 11+ (Big Sur 及以上) | `'10_15_7'`（冻结值） | 浏览器厂商冻结了 UA 中的 macOS 版本 |
| macOS 11+（UA 未冻结的冷门浏览器） | **运行时崩溃** TypeError | 正则仅匹配 `10` 开头，`null[1]` 抛异常 |
| Linux 桌面 | `undefined` | 无版本提取逻辑 |
| iOS（异常 WebView） | **运行时崩溃** TypeError | appVersion 格式异常时正则返回 null |
| Windows 11 | `'10'` | 与 Windows 10 无法区分 |

### 4.5 潜在运行时崩溃点

代码中有三处正则结果直接取 `[1]` 而无空值保护，可能抛出 `TypeError: Cannot read properties of null`：

| 位置 | 代码 | 触发条件 |
|------|------|---------|
| 第 86 行 | `/Mac OS X (10[...]+)/.exec(ua)[1]` | macOS 版本号不以 `10` 开头（如 `11_0`） |
| 第 90 行 | `/Android ([...]+)/.exec(ua)[1]` | Android UA 不含标准版本号格式 |
| 第 94-95 行 | `/OS (\d+)_(\d+)_?(\d+)?/.exec(appVersion)` | iOS 但 appVersion 不含 `OS x_y` 格式 |

---

## 5. 集成检查清单

接入 `browser.js` 后，请逐项确认以下事项：

### 基本接入

- [ ] 确认 `browser.js` 在业务脚本**之前**加载（它是 IIFE，加载即执行）
- [ ] 确认通过 `window.boInfo` 访问检测结果
- [ ] 确认 `boInfo` 四个字段（`browser`、`browserVersion`、`os`、`osVersion`）均已读取并有容错处理

### 字段使用注意

- [ ] **不要**用 `===` 与大写浏览器名比较（如 `boInfo.browser === 'Chrome'`），实际输出为小写 `'chrome'`；唯一例外是 IE 返回大写 `'IE'`
- [ ] 对 `browserVersion` 做 **字符串类型** 处理（而非 number），因为某些场景下它可能是完整的 appVersion 长字符串
- [ ] 对 `osVersion` 做 **undefined 检查**，Linux 等平台不会提取版本号
- [ ] 不要依赖 `osVersion` 区分 Windows 10 与 Windows 11
- [ ] 不要依赖 `osVersion` 获取 macOS 真实版本（11+ 已冻结为 `10_15_7`）

### WebView / 内嵌浏览器场景

- [ ] iOS WKWebView 下 `browser` 会返回 `'Netscape'`，`browserVersion` 为长字符串 — 需做特殊处理或放弃使用
- [ ] Android WebView 下 `browser` 可能为 `'chrome'` — 如需区分 WebView 与 Chrome，需自行检查 UA 中的 `wv` 标记
- [ ] 微信 / QQ / UC / 三星等内嵌浏览器均报告为 `'chrome'` 或 `'safari'`，无法区分品牌

### Edge / Opera 检测

- [ ] 当前版本**无法正确识别** Edge 和 Opera（Chromium 版），它们均报告为 `'chrome'`
- [ ] 如果业务依赖 Edge/Opera 识别，需自行补充检测逻辑或使用第三方库

### iPadOS 兼容

- [ ] iPadOS 13+ 会被识别为 `'Mac OS X'` 而非 `'iOS'` — 如需识别 iPad，需额外检查 `navigator.maxTouchPoints > 1` 等手段

### 崩溃防护

- [ ] 在 macOS 11+、异常 Android UA、异常 iOS WebView 环境下 `browser.js` 可能抛出 TypeError
- [ ] 建议用 `try-catch` 包裹引入，或在加载后验证 `window.boInfo` 是否存在：
  ```js
  try {
    // 加载 browser.js
  } catch (e) {
    window.boInfo = { browser: 'unknown', browserVersion: '', os: 'unknown', osVersion: '' };
  }
  ```

### 建议的补充检测

如果以上限制影响业务，可考虑：

- [ ] Edge 检测：检查 `navigator.userAgent` 中的 `Edg/`（新版）或 `Edge/`（旧版）
- [ ] Opera 检测：检查 `navigator.userAgent` 中的 `OPR/`
- [ ] 微信检测：检查 `navigator.userAgent` 中的 `MicroMessenger`
- [ ] iPadOS 检测：`navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1`
- [ ] Windows 11 检测：使用 `navigator.userAgentData?.platform` (Chromium 90+)
