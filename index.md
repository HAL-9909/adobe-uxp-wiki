---
title: "Adobe UXP 知识库索引"
type: index
domain: adobe-uxp
updated: 2026-04-14
---

# Adobe UXP 知识库索引

> AI 阅读入口。先读 `DOMAIN.md` 了解领域概述，再按需查阅具体页面。

---

## 核心概念（concepts/）

| 页面 | 摘要 |
|------|------|
| [executeAsModal-pattern](concepts/executeAsModal-pattern.md) | 所有文档修改操作的必要包装，提供撤销历史和进度控制 |
| [batchPlay](concepts/batchPlay.md) | 低级 Action Descriptor API，执行 Photoshop 内部命令 |
| [manifest-structure](concepts/manifest-structure.md) | manifest.json 完整结构，权限声明和入口点配置 |
| [uxp-plugin-lifecycle](concepts/uxp-plugin-lifecycle.md) | 插件从加载到卸载的完整生命周期和事件 |
| [file-system-access](concepts/file-system-access.md) | UXP 文件系统 API，读写本地文件的正确方式 |

## 核心实体（entities/）

| 页面 | 摘要 |
|------|------|
| [Document](entities/Document.md) | app.activeDocument，文档操作的核心对象 |
| [Layer](entities/Layer.md) | 图层对象，属性和操作方法 |

## 对比分析（comparisons/）

| 页面 | 摘要 |
|------|------|
| [uxp-vs-browser](comparisons/uxp-vs-browser.md) | UXP 与标准浏览器环境的差异 |
| [uxp-vs-cep](comparisons/uxp-vs-cep.md) | UXP 与旧版 CEP 框架的对比 |
| [high-level-vs-batchplay](comparisons/high-level-vs-batchplay.md) | 高级 API 与 batchPlay 的选择指南 |

## 原始参考文档（refs/）

4358 个精细清洗的官方文档，通过 `wiki_search` 工具搜索。

---

## 快速搜索示例

```
wiki_search("executeAsModal", domain="adobe-uxp")
wiki_search("Layer bounds", domain="adobe-uxp")
wiki_search("manifest permissions", domain="adobe-uxp")
```
