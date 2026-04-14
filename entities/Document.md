---
title: "Document — Photoshop 文档对象"
type: entity
domain: adobe-uxp
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/"
summary: "Document 代表 Photoshop 中一个打开的文档，是操作图层、选区、历史记录的入口，通过 app.activeDocument 获取当前文档，所有修改操作必须在 executeAsModal 中执行。"
related: ["[[Layer]]", "[[executeAsModal-pattern]]", "[[batchPlay]]"]
created: 2026-04-14
updated: 2026-04-14
confidence: high
---

# Document

## 获取文档

```js
const { app } = require("photoshop");

// 当前活动文档
const doc = app.activeDocument;

// 所有打开的文档
const allDocs = app.documents;
for (const d of allDocs) {
  console.log(d.name, d.width, d.height);
}
```

## 常用属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `name` | string | 文档名称（含扩展名） |
| `path` | string | 文件路径（未保存时为空） |
| `width` | number | 宽度（像素） |
| `height` | number | 高度（像素） |
| `resolution` | number | 分辨率（PPI） |
| `activeLayer` | Layer | 当前选中图层 |
| `activeLayers` | Layer[] | 当前选中的所有图层 |
| `layers` | LayerGroup | 顶层图层列表 |
| `colorMode` | ColorMode | 颜色模式（RGB/CMYK等） |
| `bitsPerChannel` | BitsPerChannelType | 位深度 |
| `saved` | boolean | 是否已保存 |
| `id` | number | 文档唯一 ID |

## 图层操作

```js
await doc.executeAsModal(async () => {
  // 创建像素图层
  const pixelLayer = await doc.createPixelLayer({
    name: "新像素图层",
    opacity: 100,
    blendMode: constants.BlendMode.NORMAL
  });

  // 创建组图层
  const group = await doc.createGroupLayer({
    name: "图层组",
    opacity: 100
  });

  // 创建文字图层
  const textLayer = await doc.createTextLayer({
    name: "文字图层",
    contents: "Hello UXP"
  });
}, { commandName: "创建图层" });
```

## 文档操作

```js
await doc.executeAsModal(async () => {
  // 调整画布大小
  await doc.resizeCanvas({
    width: 1920,
    height: 1080,
    anchor: constants.AnchorPosition.MIDDLECENTER
  });

  // 调整图像大小
  await doc.resizeImage({
    width: 1920,
    height: 1080,
    resolution: 72,
    resampleMethod: constants.ResampleMethod.BICUBIC
  });

  // 裁剪
  await doc.crop({
    bounds: { left: 0, top: 0, right: 800, bottom: 600 }
  });

  // 合并所有图层
  await doc.flatten();

  // 合并可见图层
  await doc.mergeVisibleLayers();
}, { commandName: "文档操作" });

// 保存（不需要 executeAsModal）
await doc.save();

// 另存为
await doc.saveAs(file, { format: "png" });

// 关闭
await doc.close(constants.SaveOptions.DONOTSAVECHANGES);
```

## 选区操作

```js
const { selection } = doc;

await doc.executeAsModal(async () => {
  // 全选
  await selection.selectAll();

  // 取消选择
  await selection.deselect();

  // 矩形选区
  await selection.select({
    bounds: { left: 100, top: 100, right: 500, bottom: 400 },
    type: constants.SelectionType.REPLACE
  });

  // 反选
  await selection.invert();
}, { commandName: "选区操作" });
```

## 历史记录

```js
const { historyStates } = doc;

await doc.executeAsModal(async () => {
  // 撤销到指定历史状态
  await doc.activeHistoryState = historyStates[0];
}, { commandName: "撤销" });
```

## 常见模式：检查文档是否存在

```js
function getActiveDoc() {
  const { app } = require("photoshop");
  if (app.documents.length === 0) {
    throw new Error("没有打开的文档");
  }
  return app.activeDocument;
}
```

## 参考

- [[Layer]] — 图层对象详解
- [[executeAsModal-pattern]] — 所有修改操作必须在其中执行
- refs: `ps_reference/classes__document.md`
