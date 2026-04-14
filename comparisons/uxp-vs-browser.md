---
title: "UXP vs 浏览器 — API 差异对照"
type: comparison
domain: adobe-uxp
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-html/General/Unsupported%20Elements/"
summary: "UXP 不是完整浏览器，支持 HTML/CSS/JS 的有限子集，理解这些差异是避免开发踩坑的关键，尤其是不支持 iframe、Service Worker、大部分 Web API。"
related: ["[[uxp-plugin-lifecycle]]", "[[file-system-access]]", "[[spectrum-components]]"]
created: 2026-04-14
updated: 2026-04-14
confidence: high
---

# UXP vs 浏览器 — API 差异对照

## 核心认知

**UXP 不是浏览器**。它是一个嵌入在 Adobe 应用中的轻量级 Web 运行时，只实现了 Web 标准的子集。把浏览器代码直接搬进 UXP 插件通常会遇到各种问题。

## HTML 支持情况

### 支持的元素

常用 HTML 元素基本都支持：`div`、`span`、`p`、`h1-h6`、`ul/ol/li`、`input`、`button`、`select`、`textarea`、`img`、`canvas`、`form`、`table` 等。

### 不支持的元素

| 元素 | 替代方案 |
|------|----------|
| `<iframe>` | 无直接替代，用 fetch 获取数据 |
| `<video>` | 不支持 |
| `<audio>` | 不支持 |
| `<embed>` | 不支持 |
| `<object>` | 不支持 |

## CSS 支持情况

### 支持

- Flexbox（完整支持）
- 基本盒模型（margin、padding、border、width、height）
- 定位（position: relative/absolute/fixed）
- 颜色、字体、文字样式
- 背景（颜色、图片）
- 过渡（transition）
- 变换（transform：translate、rotate、scale）
- CSS 变量（`--custom-property`）

### 不支持或部分支持

| CSS 特性 | 状态 |
|----------|------|
| CSS Grid | 部分支持，建议用 Flexbox |
| CSS 动画（@keyframes） | 部分支持 |
| CSS 滤镜（filter） | 部分支持 |
| `position: sticky` | 不支持 |
| `calc()` | 支持 |
| 媒体查询 | 不支持（UXP 面板大小由 PS 控制） |
| Web 字体（@font-face） | 不支持 |
| SVG 背景 | 部分支持 |

## JavaScript 支持情况

### 支持

- ES2020+ 语法（async/await、可选链、空值合并等）
- 标准内置对象（Array、Object、Map、Set、Promise 等）
- `fetch` API（需要在 manifest 中声明网络权限）
- `WebSocket`
- `localStorage` / `sessionStorage`
- `console`
- `setTimeout` / `setInterval`
- `JSON`、`Math`、`Date`

### 不支持

| API | 说明 |
|-----|------|
| `window.location` | 无页面导航概念 |
| `window.history` | 无浏览历史 |
| `window.open()` | 不能打开新窗口 |
| `document.cookie` | 不支持 |
| `IndexedDB` | 不支持，用文件系统替代 |
| `Service Worker` | 不支持 |
| `Web Worker` | 不支持 |
| `WebRTC` | 不支持 |
| `Geolocation` | 不支持 |
| `Notification` | 不支持（用 UXP 通知 API） |
| `Clipboard API` | 部分支持，需要 manifest 权限 |

## 实用判断表：我想用 X，UXP 支持吗？

| 需求 | 浏览器方案 | UXP 方案 | 支持？ |
|------|-----------|----------|--------|
| 发 HTTP 请求 | `fetch` | `fetch`（需声明域名） | ✅ |
| 读写本地文件 | File API（只读） | `localFileSystem` | ✅ |
| 持久化数据 | `localStorage` | `localStorage` 或文件 | ✅ |
| 实时通信 | WebSocket | WebSocket | ✅ |
| 绘图 | Canvas | Canvas | ✅ |
| 嵌入网页 | `<iframe>` | 无 | ❌ |
| 播放视频 | `<video>` | 无 | ❌ |
| 后台任务 | Service Worker | 无 | ❌ |
| 多线程 | Web Worker | 无 | ❌ |
| 系统通知 | Notification API | UXP 通知 API | ✅（不同） |
| 剪贴板 | Clipboard API | UXP Clipboard | ✅（需权限） |
| 拖放 | Drag and Drop API | 部分支持 | ⚠️ |

## UXP 特有 API（浏览器没有的）

```js
// Photoshop API
const { app } = require("photoshop");

// UXP 文件系统
const { localFileSystem } = require("uxp").storage;

// UXP 系统信息
const { host } = require("uxp");
console.log(host.name, host.version); // "Photoshop", "24.0.0"

// UXP 剪贴板
const { clipboard } = require("uxp");
await clipboard.writeText("复制内容");

// Spectrum Web Components（原生 UI）
// <sp-button>, <sp-textfield>, <sp-checkbox> 等
```

## 开发建议

1. **优先用 Spectrum Web Components** 而不是原生 HTML 表单元素，外观更符合 PS 风格
2. **不要引入依赖浏览器 API 的 npm 包**（如依赖 `window.location` 的路由库）
3. **网络请求必须在 manifest 中声明域名**，否则会被拦截
4. **文件操作用 UXP localFileSystem**，不要用浏览器 File API
5. **调试时用 UDT 的 DevTools**，不是浏览器 DevTools

## 参考

- [[spectrum-components]] — UXP 原生 UI 组件
- [[file-system-access]] — UXP 文件系统 API
- [[manifest-structure]] — 权限声明
- refs: `uxp-api/reference-html__General__Unsupported Elements.md`
