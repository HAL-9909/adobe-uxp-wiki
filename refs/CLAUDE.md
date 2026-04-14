# Adobe UXP Plugin Development — LLM Wiki

> 基于 Andrej Karpathy 的 LLM Wiki 方法构建。
> LLM 是这个 wiki 的**作者**，你是**主编**。

---

## 这是什么

专为 **Adobe UXP 插件开发**构建的持久化知识库，覆盖：

- Adobe UXP 官方文档（490 页）：guides / ps_reference / uxp-api / scripting / design
- Spectrum Web Components（16 页）：UXP 原生 UI 组件库
- MDN JavaScript（1355 页）：语言参考 + 指南
- MDN CSS（1225 页）：样式参考（判断 UXP 支持情况用）
- MDN HTML（251 页）：HTML 元素参考
- MDN Accessibility（169 页）：无障碍规范
- MDN Web API（853 页）：Fetch、File/Blob、Canvas、DOM、Event、Storage 等

**总计 4354 个 wiki 页面**

---

## 目录结构

```
adobe-uxp-wiki/
├── CLAUDE.md              ← 本文件（知识库 schema，LLM 必读）
├── raw/                   ← 原始素材符号链接（实际在 ../adobe-uxp-docs/）
└── wiki/                  ← LLM 生成和维护的 Markdown 页面
    ├── index.md           ← 全局索引（每次 ingest 后更新）
    ├── log.md             ← 追加式操作日志
    ├── overview.md        ← 知识库综述
    ├── guides/            ← UXP 开发指南（P0 精细清洗）
    ├── ps_reference/      ← Photoshop API 参考（P0 精细清洗）
    ├── uxp-api/           ← UXP API 参考（P1）
    ├── scripting/         ← UXP 脚本参考
    ├── design/            ← 插件 UI 设计规范
    ├── spectrum-wc/       ← Spectrum Web Components（P2）
    ├── mdn-js/            ← MDN JavaScript 参考（P3，批量清洗）
    ├── mdn-css/           ← MDN CSS 参考（P3）
    ├── mdn-html/          ← MDN HTML 参考（P3）
    ├── mdn-a11y/          ← MDN 无障碍参考（P3）
    └── mdn-api/           ← MDN Web API 参考（P2）
```

原始文档（raw，不可变）：已归档，可从 source URL 重新抓取。
知识库路径：`~/Documents/知识库/Adobe UXP/`

---

## Wiki 页面规范

每个 wiki 文件必须包含标准 frontmatter：

```yaml
---
title: "页面标题"
type: guide | api-reference | javascript-reference | css-reference | html-reference | web-api-reference | accessibility-reference | component-reference
module: guides | ps_reference | uxp-api | scripting | design | spectrum-wc | mdn-js | mdn-css | mdn-html | mdn-a11y | mdn-api
source: "原始 URL"
summary: "一句话摘要（≤200字，中文优先，精确描述核心内容）"
tags: ["tag1", "tag2"]
wikilinks: ["[[相关页面1]]", "[[相关页面2]]"]
confidence: high | medium | low
---
```

**命名规范**：路径层级用 `__` 分隔，如 `guides/getting-started__creating-your-first-plugin.md`

**confidence 标准**：
- `high`：精细清洗过，summary 准确，wikilinks 完整
- `medium`：批量清洗，内容完整但未精细化
- `low`：内容残缺或 summary 不准确

---

## 三大核心操作

### 1. Ingest（摄入新来源）

当添加新文档时，按顺序执行：

```bash
# Step 1: 抓取原始文档（使用 xcrawl-wiki-builder skill）
# 参考 ~/.openclaw/skills/xcrawl-wiki-builder/SKILL.md

# Step 2: 清洗为 wiki 格式后，复制到知识库
# cp -r <wiki_output>/ ~/Documents/知识库/Adobe\ UXP/

# Step 3: 更新 qmd 搜索索引
cd ~/Documents/知识库/Adobe\ UXP && qmd update
```

在 `wiki/log.md` 追加记录：
```
## [YYYY-MM-DD] ingest | <来源名称> (<N> pages)
```

### 2. Query（查询）

回答问题时：
1. 先读 `wiki/index.md` 定位相关页面（L0 导航，约 200 token）
2. 读取相关 wiki 文件（L2 内容，2-5K token）
3. 综合答案，用 `[[wikilinks]]` 引用来源
4. 有价值的回答可回存为新 wiki 页面

**qmd 搜索**（推荐，减少 token 消耗）：
```bash
cd ~/Downloads/adobe-uxp-wiki
qmd search "Document createLayer"
qmd query "how to create a new layer in Photoshop"
```

### 3. Lint（健康检查）

定期运行，结果保存到 `outputs/lint-YYYY-MM-DD.md`：

检查项：
- 孤立页面（无入链的 wiki 文件）
- 缺失 wikilinks 的 P0 文件
- summary 为空或过短（< 20 字）的文件
- source URL 失效的文件
- 被提及但未创建独立页面的概念

---

## 精细清洗优先级

**P0（最高优先级，需 AI 深度清洗）**：
- `guides/`（40 页）— UXP 入门和核心概念，开发者最常查
- `ps_reference/classes/`（124 页）— Photoshop 核心 API 类

**P1**：
- `uxp-api/reference-js/` — UXP JS API
- `ps_reference/objects/` — PS API 对象

**P2**：
- `spectrum-wc/`（16 页）— UI 组件
- `mdn-api/`（853 页）— Web API

**P3（批量清洗即可，confidence: medium）**：
- `mdn-js/`、`mdn-css/`、`mdn-html/`、`mdn-a11y/`

精细清洗标准：
- `summary` 改为中文，准确描述核心内容（不是截断的第一行）
- `wikilinks` 填充 3-8 个相关页面
- 正文去除冗余导航文字，保留代码示例
- `confidence` 升级为 `high`

---

## Wikilinks 约定

使用 Obsidian 兼容的 `[[页面名]]` 格式：

```
[[Document]]          → ps_reference/classes__document.md
[[Layer]]             → ps_reference/classes__layer.md
[[fetch]]             → uxp-api/reference-js__Global Members__Data Transfers__fetch.md
[[sp-button]]         → spectrum-wc/components__button.md
[[Promise]]           → mdn-js/JavaScript__Reference__Global_Objects__Promise.md
```

---

## 搜索工具（qmd）

知识库已建立 qmd 搜索索引，支持 BM25 关键词搜索：

```bash
# 搜索（在知识库目录下运行）
cd ~/Documents/知识库/Adobe\ UXP
qmd search "createLayer"

# 查看索引状态
qmd status

# 重建索引（内容大量更新后）
qmd update
```

---

## 日志格式

```markdown
## [2026-04-14] ingest | MDN JavaScript (1329 pages)
## [2026-04-14] ingest | MDN CSS (1226 pages)
## [2026-04-14] ingest | MDN HTML (251 pages)
## [2026-04-14] ingest | MDN Accessibility (169 pages)
## [2026-04-14] ingest | MDN Web API (853 pages)
## [2026-04-14] ingest | Spectrum Web Components (16 pages)
## [2026-04-14] clean | all groups (4354 wiki pages)
## [2026-04-14] index | qmd adobe-uxp initialized
```

---

## 抓取状态（Marker）

每个 `adobe-uxp-docs/<group>/_crawl_marker.json` 记录：

| 字段 | 含义 |
|------|------|
| `total_urls` | URL 列表总数 |
| `crawled_files` | 已抓取文件数 |
| `failed` | 失败数 |
| `wiki_cleaned` | 是否已清洗为 wiki |
| `wiki_files` | wiki 文件数 |
| `method` | 抓取方式（github-raw-api / xcrawl-scrape / html-to-markdown） |

汇总状态：`~/Downloads/adobe-uxp-docs/_summary_marker.json`
