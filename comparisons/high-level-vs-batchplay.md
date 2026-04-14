---
title: "高级 API vs batchPlay — 选择原则"
type: comparison
domain: adobe-uxp
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/"
summary: "高级 API（Document/Layer 等）可读性好、类型安全，应优先使用；batchPlay 功能更全但复杂，仅在高级 API 不够用时使用，两者都必须在 executeAsModal 中调用。"
related: ["[[batchPlay]]", "[[Document]]", "[[Layer]]", "[[executeAsModal-pattern]]"]
created: 2026-04-14
updated: 2026-04-14
confidence: high
---

# 高级 API vs batchPlay — 选择原则

## 决策树

```
我需要操作 Photoshop
    │
    ▼
高级 API（Document/Layer/Selection 等）能做吗？
    │
    ├─ 能 → 用高级 API ✅
    │
    └─ 不能 → 用 batchPlay
                │
                ├─ 从 PS 动作录制获取命令
                └─ 或查阅 Action Descriptor 文档
```

## 对比表

| 维度 | 高级 API | batchPlay |
|------|----------|-----------|
| 可读性 | 高（语义清晰） | 低（JSON 描述符） |
| 类型安全 | 有 TypeScript 类型 | 无 |
| 功能覆盖 | 常用操作（约 70%） | 所有 PS 操作（100%） |
| 调试难度 | 低 | 高 |
| 性能 | 略慢（有封装开销） | 略快（直接调用） |
| 文档质量 | 好 | 一般 |
| 推荐程度 | 优先使用 | 备用方案 |

## 高级 API 示例

```js
const { app, constants } = require("photoshop");

await app.activeDocument.executeAsModal(async () => {
  const doc = app.activeDocument;

  // 清晰、可读
  const layer = await doc.createPixelLayer({ name: "背景" });
  layer.opacity = 80;
  layer.blendMode = constants.BlendMode.MULTIPLY;
  layer.visible = true;

}, { commandName: "创建图层" });
```

## 等效的 batchPlay 示例

```js
const { batchPlay } = require("photoshop").action;

await app.activeDocument.executeAsModal(async () => {
  // 复杂、难读，但功能相同
  await batchPlay([
    {
      _obj: "make",
      _target: [{ _ref: "layer" }],
      name: "背景",
      using: {
        _obj: "layer",
        opacity: { _unit: "percentUnit", _value: 80 },
        mode: { _enum: "blendMode", _value: "multiply" }
      }
    }
  ], { synchronousExecution: false });
}, { commandName: "创建图层" });
```

## 必须用 batchPlay 的场景

高级 API 目前未覆盖的操作，只能用 batchPlay：

```js
// 1. 应用滤镜（高级 API 没有滤镜方法）
await batchPlay([{
  _obj: "gaussianBlur",
  radius: { _unit: "pixelsUnit", _value: 5 }
}], { synchronousExecution: false });

// 2. 色彩平衡调整
await batchPlay([{
  _obj: "colorBalance",
  colorBalanceType: { _enum: "colorBalanceType", _value: "midtones" },
  cyanRed: 20,
  magentaGreen: -10,
  yellowBlue: 5,
  preserveLuminosity: true
}], { synchronousExecution: false });

// 3. 智能锐化
await batchPlay([{
  _obj: "smartSharpen",
  amount: { _unit: "percentUnit", _value: 100 },
  radius: { _unit: "pixelsUnit", _value: 1.0 },
  noise: { _unit: "percentUnit", _value: 10 }
}], { synchronousExecution: false });

// 4. 图层样式（投影、发光等）
await batchPlay([{
  _obj: "set",
  _target: [{ _ref: "layer", _enum: "ordinal", _value: "targetEnum" }],
  to: {
    _obj: "layer",
    layerEffects: {
      _obj: "layerEffects",
      dropShadow: {
        _obj: "dropShadow",
        enabled: true,
        opacity: { _unit: "percentUnit", _value: 75 },
        distance: { _unit: "pixelsUnit", _value: 5 }
      }
    }
  }
}], { synchronousExecution: false });
```

## 混合使用模式（推荐）

```js
await app.activeDocument.executeAsModal(async () => {
  const doc = app.activeDocument;

  // 用高级 API 做能做的事
  const layer = await doc.createPixelLayer({ name: "效果图层" });

  // 用 batchPlay 做高级 API 做不到的事（应用滤镜）
  await batchPlay([{
    _obj: "gaussianBlur",
    radius: { _unit: "pixelsUnit", _value: 3 }
  }], { synchronousExecution: false });

  // 再用高级 API 收尾
  layer.opacity = 90;

}, { commandName: "创建效果图层" });
```

## 参考

- [[batchPlay]] — batchPlay 详细用法
- [[Document]] — 高级 API 文档对象
- [[Layer]] — 高级 API 图层对象
- [[executeAsModal-pattern]] — 两者都必须在其中执行
