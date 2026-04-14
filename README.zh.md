<div align="center">

# 🎨 Adobe UXP Wiki

**Adobe UXP 插件开发结构化知识库 — 基于 Karpathy 的 LLM Wiki 方法构建。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Pages](https://img.shields.io/badge/pages-510%2B-blue?style=flat-square)](#目录结构)
[![LLM-WikiMind](https://img.shields.io/badge/powered%20by-LLM--WikiMind-green?style=flat-square)](https://github.com/HAL-9909/llm-wikimind)

[English](README.md) | **中文**

*[LLM-WikiMind](https://github.com/HAL-9909/llm-wikimind) 的领域模块 — 可独立使用，也可接入本地 AI 知识库。*

</div>

---

## 这是什么？

这是一个专为 **Adobe UXP 插件开发**（Photoshop / InDesign）整理的、AI 可直接使用的结构化知识库。

它遵循 [Karpathy 的 LLM Wiki 方法](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)：不是把原始文档堆给 LLM，而是把知识预先编译成结构化的 Markdown 页面，让 AI 能即时搜索和推理。

> *"与其对原始文档做 RAG，不如让 LLM 把它们编译成一个活的 Wiki —— 结构化、精心整理、持续改进。"*
> — [@karpathy](https://x.com/karpathy/status/2039805659525644595)，1700 万次浏览

**收录内容：**

- 5 个手工整理的**核心概念页** — executeAsModal、batchPlay、manifest.json、插件生命周期、文件系统访问
- 2 个**实体页** — Document、Layer（最常用的两个 Photoshop API 对象）
- 3 个**对比分析页** — UXP vs Browser、UXP vs CEP、高级 API vs batchPlay
- 309 个 **UXP API 参考**页（官方文档，清洗后建索引）
- 124 个 **Photoshop API 参考**页（`ps_reference`）
- 40 个**开发者指南**（Adobe 官方指南）
- 16 个 **Spectrum Web Components** 参考页
- 12 个设计规范 + 脚本参考页

---

## 目录结构

```
adobe-uxp/
├── DOMAIN.md              ← 领域说明 + 关键词（LLM-WikiMind MCP 自动感知）
├── index.md               ← AI 导航索引
│
├── concepts/              ← 核心概念（AI 的理解层）
│   ├── executeAsModal-pattern.md
│   ├── batchPlay.md
│   ├── manifest-structure.md
│   ├── uxp-plugin-lifecycle.md
│   └── file-system-access.md
│
├── entities/              ← 关键 API 对象
│   ├── Document.md
│   └── Layer.md
│
├── comparisons/           ← 横向对比分析
│   ├── uxp-vs-browser.md
│   ├── uxp-vs-cep.md
│   └── high-level-vs-batchplay.md
│
└── refs/                  ← 官方参考文档（只读，BM25 索引）
    ├── uxp-api/           ← 309 个 UXP API 参考页
    ├── ps_reference/      ← 124 个 Photoshop API 参考页
    ├── guides/            ← 40 个官方开发者指南
    ├── spectrum-wc/       ← 16 个 Spectrum Web Components 页
    ├── design/            ← 7 个 UX 设计规范页
    └── scripting/         ← 5 个脚本参考页
```

---

## 使用方式

### 方式 A — 配合 LLM-WikiMind 使用（推荐）

本知识库专为 [LLM-WikiMind](https://github.com/HAL-9909/llm-wikimind) 设计，后者提供带 BM25 搜索的本地 MCP Server。

**1. 安装 LLM-WikiMind：**

```bash
pip3 install qmd
git clone https://github.com/HAL-9909/llm-wikimind
cd llm-wikimind && ./wikimind init
```

**2. 将本知识库添加为领域：**

```bash
# 克隆到你的 wiki 领域目录
git clone https://github.com/HAL-9909/adobe-uxp-wiki "$WIKIMIND_ROOT/adobe-uxp"

# 构建搜索索引
cd "$WIKIMIND_ROOT" && qmd index adobe-uxp adobe-uxp
```

**3. 你的 AI 现在懂 UXP 了。** 直接提问：

> "executeAsModal 怎么用？"
> "UXP 和 CEP 有什么区别？"
> "Document API 有哪些方法？"

MCP Server 会在回答前先搜索知识库 —— 不会把 CEP 的旧 API 当 UXP 用，不会把浏览器 API 当 UXP 环境。

**4. 持续扩充** — 安装 ingest skill，边学边积累：

```bash
npx clawhub@latest install wikimind-ingest
```

然后说：*"把这篇文章加到我的知识库：[粘贴 URL 或内容]"*

---

### 方式 B — 独立使用（任意 AI 客户端）

直接克隆，把相关页面粘贴到上下文，或接入任何基于文件的 RAG 工具：

```bash
git clone https://github.com/HAL-9909/adobe-uxp-wiki
```

---

### 方式 C — 直接在 GitHub 浏览

概念页和对比页都是人类可读的，可以直接在 GitHub 上查阅：

- [executeAsModal 模式](concepts/executeAsModal-pattern.md) — UXP 最重要的概念
- [UXP vs Browser](comparisons/uxp-vs-browser.md) — 与标准 Web 开发的差异
- [UXP vs CEP](comparisons/uxp-vs-cep.md) — 从旧插件系统迁移
- [batchPlay](concepts/batchPlay.md) — 低级 Photoshop 命令 API
- [manifest.json 结构](concepts/manifest-structure.md) — 插件配置参考

---

## 为什么要做这个？

Adobe UXP 文档分散在多个网站，经常过时，难以搜索。基于网络训练的 LLM 经常把 UXP 和 CEP（旧插件系统）搞混，或者误以为标准浏览器 API 在 UXP 环境中可用。

本知识库通过把知识预编译成 AI 易于搜索和推理的形式来解决这个问题 —— 遵循 Karpathy 描述的个人知识库构建方法。

---

## 由 LLM-WikiMind 驱动

本知识库是 [LLM-WikiMind](https://github.com/HAL-9909/llm-wikimind) 的领域模块：

- 🔍 **BM25 搜索** — 即时、本地、无需 Embedding
- 🔄 **自动同步** — 新增页面后 10 秒内 MCP Server 自动感知
- 🤖 **MCP 工具** — `wiki_search`、`wiki_get`、`wiki_ingest_note` 等
- 📝 **Ingest Skill** — 说"加到知识库"，AI 自动完成

安装 MCP 配置 Skill：`npx clawhub@latest install llm-wikimind-mcp`

安装 Ingest Skill：`npx clawhub@latest install wikimind-ingest`

---

## 贡献

欢迎 PR：
- 新概念页（插件面板、网络请求、Storage API 等）
- 随 Adobe 新版本更新的实体页
- 更多对比分析页

请遵循 `DOMAIN.md` 中的 frontmatter 格式规范。

---

## License

MIT — 自由使用，欢迎注明来源。

`refs/` 下的参考文档来源于 Adobe 官方文档，版权归原作者所有。
