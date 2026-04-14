---
title: "Layer — Photoshop 图层对象"
type: entity
domain: adobe-uxp
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/"
summary: "Layer 是所有图层类型的基类，包含名称、可见性、不透明度、混合模式等通用属性，子类 PixelLayer/GroupLayer/TextLayer/AdjustmentLayer 提供各自特有的方法。"
related: ["[[Document]]", "[[executeAsModal-pattern]]"]
created: 2026-04-14
updated: 2026-04-14
confidence: high
---

# Layer

## 图层类型体系

```
Layer (基类)
├── PixelLayer      — 像素图层（普通图层）
├── GroupLayer      — 图层组
├── TextLayer       — 文字图层
├── AdjustmentLayer — 调整图层
├── ShapeLayer      — 形状图层
└── SmartObjectLayer — 智能对象
```

判断图层类型：

```js
const { constants } = require("photoshop");

const layer = doc.activeLayers[0];
switch (layer.kind) {
  case constants.LayerKind.NORMAL:       // 像素图层
  case constants.LayerKind.GROUP:        // 图层组
  case constants.LayerKind.TEXT:         // 文字图层
  case constants.LayerKind.ADJUSTMENT:   // 调整图层
  case constants.LayerKind.SMARTOBJECT:  // 智能对象
}
```

## 通用属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `name` | string | 图层名称 |
| `visible` | boolean | 是否可见 |
| `opacity` | number | 不透明度 0-100 |
| `blendMode` | BlendMode | 混合模式 |
| `bounds` | Bounds | 图层边界 {left, top, right, bottom} |
| `boundsNoEffects` | Bounds | 不含效果的边界 |
| `kind` | LayerKind | 图层类型 |
| `id` | number | 图层唯一 ID |
| `parent` | GroupLayer | 父图层组 |
| `locked` | boolean | 是否锁定 |
| `allLocked` | boolean | 是否完全锁定 |
| `isBackgroundLayer` | boolean | 是否是背景图层 |

## 通用操作

```js
await doc.executeAsModal(async () => {
  const layer = doc.activeLayers[0];

  // 修改属性
  layer.name = "重命名";
  layer.visible = false;
  layer.opacity = 50;
  layer.blendMode = constants.BlendMode.MULTIPLY;

  // 删除图层
  await layer.delete();

  // 复制图层
  const copy = await layer.duplicate();

  // 移动图层（到另一个文档）
  await layer.move(targetDoc, constants.ElementPlacement.PLACEATEND);

  // 链接图层
  await layer.link(anotherLayer);

  // 栅格化（智能对象/形状/文字 → 像素）
  await layer.rasterize(constants.RasterizeType.ENTIRELAYER);
}, { commandName: "图层操作" });
```

## 遍历图层树

```js
// 递归遍历所有图层
function traverseLayers(layers, depth = 0) {
  for (const layer of layers) {
    console.log("  ".repeat(depth) + layer.name, layer.kind);
    if (layer.kind === constants.LayerKind.GROUP) {
      traverseLayers(layer.layers, depth + 1);
    }
  }
}

traverseLayers(doc.layers);
```

## TextLayer 特有操作

```js
await doc.executeAsModal(async () => {
  const textLayer = doc.activeLayers[0]; // 假设是文字图层

  // 修改文字内容
  textLayer.textItem.contents = "新文字内容";

  // 修改字体
  textLayer.textItem.font = "Arial-BoldMT";
  textLayer.textItem.size = 24;

  // 修改颜色
  const color = new SolidColor();
  color.rgb.red = 255;
  color.rgb.green = 0;
  color.rgb.blue = 0;
  textLayer.textItem.color = color;
}, { commandName: "修改文字" });
```

## GroupLayer 特有操作

```js
await doc.executeAsModal(async () => {
  const group = doc.activeLayers[0]; // 假设是图层组

  // 访问组内图层
  for (const child of group.layers) {
    console.log(child.name);
  }

  // 展开/折叠组
  group.expanded = true;
}, { commandName: "操作图层组" });
```

## 常见模式：按名称查找图层

```js
function findLayerByName(layers, name) {
  for (const layer of layers) {
    if (layer.name === name) return layer;
    if (layer.kind === constants.LayerKind.GROUP) {
      const found = findLayerByName(layer.layers, name);
      if (found) return found;
    }
  }
  return null;
}

const targetLayer = findLayerByName(doc.layers, "背景");
```

## 参考

- [[Document]] — 通过 doc.layers 访问图层
- [[executeAsModal-pattern]] — 所有修改操作必须在其中执行
- refs: `ps_reference/classes__layer.md`
- refs: `ps_reference/classes__textlayer.md`
