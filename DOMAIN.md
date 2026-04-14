---
title: "Adobe UXP 插件开发"
keywords: [Adobe UXP, Photoshop 插件, UXP plugin, executeAsModal, batchPlay, manifest.json, Layer, Document, Spectrum, UDT, CEP, InDesign, uxp-api, ps_reference]
---

# Adobe UXP 插件开发 — 领域说明

## 领域范围

Adobe UXP（Unified Extensibility Platform）是 Adobe 用于开发 Photoshop、InDesign 等应用插件的现代化平台，基于 Web 技术（HTML/CSS/JS）。

本领域知识库覆盖：
- UXP 插件架构与生命周期
- Photoshop API（ps_reference）
- UXP API（文件系统、网络、UI 组件）
- Spectrum Web Components（UXP 原生 UI 库）
- MDN Web 标准参考（JS/CSS/HTML/Web API）
- 开发工具链（UDT、调试、打包发布）

## 关键概念速览

| 概念 | 说明 | 详见 |
|------|------|------|
| executeAsModal | Photoshop 操作必须在 modal 上下文中执行 | `concepts/executeAsModal-pattern.md` |
| manifest.json | 插件元数据和入口配置 | `concepts/manifest-structure.md` |
| UXP vs Browser | UXP 不是完整浏览器，有 API 差异 | `comparisons/uxp-vs-browser.md` |
| batchPlay | 低级 Photoshop 操作 API | `concepts/batchPlay.md` |
| Spectrum WC | UXP 原生 UI 组件库 | `entities/spectrum-components.md` |

## 目录说明

| 目录 | 内容 | 文件数 |
|------|------|--------|
| `concepts/` | 核心概念综合页，AI 理解 UXP 生态的关键 | 动态增长 |
| `entities/` | 关键 API 类和组件的综合实体页 | 动态增长 |
| `comparisons/` | 对比分析（UXP vs CEP、UXP vs Browser 等） | 动态增长 |
| `sources/` | 原始资料摘要 | 动态增长 |
| `refs/` | 批量抓取的参考文档（只读，4358 个文件） | 4358 |

## refs/ 文件规范

refs/ 下的文件使用以下 frontmatter：

```yaml
---
title: "页面标题"
type: guide | api-reference | javascript-reference | css-reference | html-reference | web-api-reference | accessibility-reference | component-reference
module: guides | ps_reference | uxp-api | scripting | design | spectrum-wc | mdn-js | mdn-css | mdn-html | mdn-a11y | mdn-api
source: "原始 URL"
summary: "一句话摘要"
tags: ["tag1", "tag2"]
confidence: high
---
```

## 搜索

```bash
cd ~/Documents/知识库
qmd search "Document createLayer"
qmd search "executeAsModal"
```
