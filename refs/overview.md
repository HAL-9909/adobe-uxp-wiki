# Adobe UXP 插件开发 — 知识库总览

> 本文件是 AI 阅读本知识库的入口。先读这里，再按需查阅具体页面。

---

## UXP 是什么

UXP（Unified Extensibility Platform）是 Adobe 的统一插件开发平台，允许用 HTML + CSS + JavaScript 开发 Photoshop 插件。它使用专用渲染引擎（非完整浏览器），支持标准 Web 技术的子集，同时提供直接操控 Photoshop 的专属 API。

---

## 核心概念（必须理解）

### 1. executeAsModal
任何修改文档或应用状态的操作，**必须**包在 `executeAsModal` 里执行。这是 UXP 最重要的概念，没有对应的 Web 概念。
→ 详见 [[guides/ps_basics__index]]

### 2. batchPlay
当 DOM API 未暴露某个 Photoshop 功能时，用 `batchPlay` 直接向 Photoshop 事件队列发送 actionJSON 指令。
→ 详见 [[ps_reference/media__batchplay]]

### 3. manifest.json
插件的配置文件，声明权限（网络域名、文件访问等）、入口点、最低版本要求。
→ 详见 [[guides/uxp_guide__uxp-misc__manifest-v4]] 和 [[guides/uxp_guide__uxp-misc__manifest-v5]]

### 4. Photoshop DOM
通过全局 `app` 对象访问 Photoshop 的文档、图层、颜色等。
→ 详见 [[ps_reference/classes__photoshop]]（app 对象）

### 5. UXP 的 HTML/CSS 限制
UXP 不是完整浏览器，`<ul>`、`<li>`、`<i>` 等元素不支持，`onclick=` 内联事件不支持，必须用 `addEventListener`。
→ 详见 [[uxp-api/reference-html__General__Unsupported Elements]]

---

## 知识库结构

```
wiki/
├── index.md          ← 完整索引（485 个页面）
├── overview.md       ← 本文件
├── guides/           ← 40 个页面：开发指南、调试、发布
├── ps_reference/     ← 124 个页面：Photoshop DOM API
├── uxp-api/          ← 309 个页面：UXP 运行时 API
├── scripting/        ← 5 个页面：脚本开发
└── design/           ← 7 个页面：UI 设计规范
```

---

## 开发流程速查

| 阶段 | 关键文件 |
|------|---------|
| 环境搭建 | [[guides/devtool__installation]] |
| 创建插件 | [[guides/getting-started__creating-your-first-plugin]] |
| 配置 manifest | [[guides/uxp_guide__uxp-misc__manifest-v4]] |
| 操作文档/图层 | [[ps_reference/classes__document]] [[ps_reference/classes__layer]] |
| 网络请求 | [[uxp-api/reference-js__Global Members__Data Transfers__fetch]] |
| 文件读写 | [[uxp-api/reference-js__Modules__fs]] |
| UI 组件 | [[uxp-api/reference-spectrum__Spectrum Web Components]] |
| 调试 | [[guides/debugging]] |
| 打包发布 | [[guides/distribution__packaging-your-plugin]] |

---

## Photoshop API 主要对象

| 对象 | 说明 | 文件 |
|------|------|------|
| `app` (Photoshop) | 顶层对象，访问所有 PS 功能 | [[ps_reference/classes__photoshop]] |
| `Document` | 单个文档 | [[ps_reference/classes__document]] |
| `Layer` | 图层 | [[ps_reference/classes__layer]] |
| `Channel` | 通道 | [[ps_reference/classes__channel]] |
| `Color` / `SolidColor` | 颜色 | [[ps_reference/classes__solidcolor]] |
| `Action` / `ActionSet` | 动作 | [[ps_reference/classes__action]] |
| `History` | 历史记录 | [[ps_reference/classes__historystate]] |

---

## UXP API 主要模块

| 模块 | 说明 | 文件 |
|------|------|------|
| `fetch` | 网络请求（需 manifest 权限） | [[uxp-api/reference-js__Global Members__Data Transfers__fetch]] |
| `localFileSystem` | 文件系统访问 | [[uxp-api/reference-js__Modules__Persistent File Storage__localFileSystem]] |
| `SecureStorage` | 安全键值存储 | [[uxp-api/reference-js__Modules__Key-Value Storage__SecureStorage]] |
| `Clipboard` | 剪贴板（需 manifest v5） | [[uxp-api/reference-js__Global Members__Data Transfers__Clipboard]] |
| Spectrum 组件 | Adobe 原生 UI 组件 | [[uxp-api/reference-spectrum__Spectrum Web Components]] |
