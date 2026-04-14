---
title: "UXP vs CEP — 插件平台对比"
type: comparison
domain: adobe-uxp
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_for_you/uxp_for_cep_devs/"
summary: "UXP 是 Adobe 的新一代插件平台，CEP 是旧平台，UXP 更现代但 API 覆盖尚不完整，CEP 更成熟但已停止新功能开发，新项目推荐 UXP。"
related: ["[[uxp-plugin-lifecycle]]", "[[batchPlay]]", "[[manifest-structure]]"]
created: 2026-04-14
updated: 2026-04-14
confidence: high
---

# UXP vs CEP — 插件平台对比

## 一句话总结

- **CEP**：旧平台，基于 Chromium + Node.js + ExtendScript，成熟稳定，Adobe 已停止新功能开发
- **UXP**：新平台，基于轻量 Web 运行时，更现代的 API，Adobe 主推，是未来方向

## 核心差异对比

| 特性 | CEP | UXP |
|------|-----|-----|
| 发布年份 | 2013 | 2021 |
| 底层技术 | Chromium + Node.js | 轻量 Web 运行时 |
| 脚本语言 | ExtendScript（ES3）+ JS | 现代 JS（ES2020+） |
| PS API 访问 | 通过 ExtendScript 桥接 | 直接调用（无桥接延迟） |
| UI 技术 | 完整 HTML/CSS/JS | HTML/CSS/JS 子集 |
| 原生 UI 组件 | 无（自己写 CSS） | Spectrum Web Components |
| 性能 | 较慢（跨进程通信） | 更快（同进程） |
| 调试工具 | Chrome DevTools | UXP Developer Tool |
| 文件系统 | Node.js fs 模块 | UXP localFileSystem |
| 网络请求 | Node.js http/fetch | fetch（需声明权限） |
| 打包格式 | `.zxp` | `.ccx` |
| Adobe 支持 | 维护模式，不加新功能 | 主动开发，持续更新 |

## 概念对照

| CEP 概念 | UXP 对应 |
|----------|----------|
| `CSInterface` | `require("uxp")` |
| `evalScript()` | 直接调用 PS API |
| ExtendScript | 无（直接用现代 JS） |
| `csxs/manifest.xml` | `manifest.json` |
| Panel HTML | `index.html`（同） |
| `window.__adobe_cep__` | `require("photoshop")` |
| `CSEvent` | UXP 事件系统 |
| `node_modules` | 有限支持（无 Node.js API） |

## 迁移指南：CEP → UXP

### ExtendScript 代码迁移

```js
// CEP/ExtendScript（旧）
var doc = app.activeDocument;
var layer = doc.activeLayer;
layer.name = "新名称";

// UXP（新）
const { app } = require("photoshop");
await app.activeDocument.executeAsModal(async () => {
  const layer = app.activeDocument.activeLayers[0];
  layer.name = "新名称";
}, { commandName: "重命名图层" });
```

### evalScript 迁移

```js
// CEP（旧）：通过 evalScript 调用 ExtendScript
csInterface.evalScript('app.activeDocument.activeLayer.name', (result) => {
  console.log(result);
});

// UXP（新）：直接调用
const { app } = require("photoshop");
const name = app.activeDocument.activeLayers[0].name;
console.log(name);
```

### 文件系统迁移

```js
// CEP（旧）：Node.js fs
const fs = require("fs");
const content = fs.readFileSync("/path/to/file", "utf8");

// UXP（新）：localFileSystem
const { localFileSystem: fs } = require("uxp").storage;
const file = await fs.getFileForOpening();
const content = await file.read({ format: storage.formats.utf8 });
```

## 何时选择 UXP vs CEP

**选 UXP（新项目推荐）**：
- 新开发的插件
- 需要现代 JS 特性
- 希望 UI 与 PS 主题一致（Spectrum）
- 目标是 Photoshop 23.0+ 用户

**选 CEP（特殊情况）**：
- 需要 Node.js 原生模块（如 sharp 图像处理）
- 需要访问 UXP 尚未暴露的 PS 功能
- 维护现有 CEP 插件，迁移成本高
- 需要支持旧版 Photoshop（< 22.0）

## UXP 尚未覆盖的 CEP 功能

部分 CEP 能做但 UXP 目前还不能做的事：
- 访问某些底层 PS 功能（可用 batchPlay 绕过）
- 使用 Node.js 原生模块
- 完整的 DOM 操作（UXP 有限制）

对于 UXP 高级 API 未覆盖的操作，通常可以用 `batchPlay` 实现。

## 参考

- [[batchPlay]] — UXP 中访问底层 PS 功能的方式
- [[uxp-plugin-lifecycle]] — UXP 插件生命周期
- refs: `guides/uxp_for_you__uxp_for_cep_devs.md`
