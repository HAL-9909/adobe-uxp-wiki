---
title: "batchPlay — 低级 Photoshop 操作 API"
type: concept
domain: adobe-uxp
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/batchplay/"
summary: "batchPlay 是 UXP 中执行任意 Photoshop 操作的低级 API，对应 ExtendScript 的 executeAction，能做高级 API 未暴露的所有操作，但必须在 executeAsModal 中调用。"
related: ["[[executeAsModal-pattern]]", "[[Document]]", "[[high-level-vs-batchplay]]"]
created: 2026-04-14
updated: 2026-04-14
confidence: high
---

# batchPlay — 低级 Photoshop 操作 API

## 是什么

`batchPlay` 是 UXP 暴露的最底层 Photoshop 操作接口，直接对应 PS 内部的 Action Descriptor 系统（即 ExtendScript 时代的 `executeAction`）。

**核心价值**：高级 API（Document/Layer 等）只暴露了常用操作，而 batchPlay 可以执行 Photoshop 支持的**所有**操作——包括高级 API 没有封装的功能。

## 基本用法

```js
const { batchPlay } = require("photoshop").action;
const { app } = require("photoshop");

await app.activeDocument.executeAsModal(async () => {
  const result = await batchPlay(
    [
      {
        _obj: "make",           // 操作类型
        _target: [{ _ref: "layer" }],  // 操作目标
        name: "新图层",          // 参数
        using: {
          _obj: "layer",
          color: { _obj: "RGBColor", red: 255, green: 0, blue: 0 }
        }
      }
    ],
    { synchronousExecution: false }  // 选项
  );
  console.log(result); // 操作结果
}, { commandName: "创建图层" });
```

## 如何获取 batchPlay 命令

最实用的方法：**从 PS 动作录制中获取**。

1. 打开 PS → 窗口 → 动作
2. 点击"录制"按钮
3. 手动执行你想自动化的操作
4. 停止录制
5. 在 UDT（UXP Developer Tool）的控制台中运行：

```js
// 在 UDT 控制台中运行，获取最近一次操作的 descriptor
const { action } = require("photoshop");
// 查看历史记录中的操作
```

或者使用 **Alchemist 插件**（Adobe 官方工具），可以实时捕获所有 PS 操作的 Action Descriptor。

## 常用操作示例

### 创建像素图层

```js
await batchPlay([{
  _obj: "make",
  _target: [{ _ref: "layer" }],
  name: "像素图层",
  using: { _obj: "layer" }
}], { synchronousExecution: false });
```

### 填充选区/图层

```js
await batchPlay([{
  _obj: "fill",
  using: { _enum: "fillContents", _value: "foregroundColor" },
  opacity: { _unit: "percentUnit", _value: 100 },
  mode: { _enum: "blendMode", _value: "normal" }
}], { synchronousExecution: false });
```

### 调整色阶

```js
await batchPlay([{
  _obj: "levels",
  _target: [{ _ref: "adjustmentLayer" }],
  presetKind: { _enum: "presetKindType", _value: "presetKindCustom" },
  adjustment: [{
    _obj: "levelsAdjustment",
    channel: { _ref: "channel", _enum: "channel", _value: "composite" },
    input: [0, 255],
    gamma: 1.0,
    output: [0, 255]
  }]
}], { synchronousExecution: false });
```

### 高斯模糊

```js
await batchPlay([{
  _obj: "gaussianBlur",
  radius: { _unit: "pixelsUnit", _value: 5.0 }
}], { synchronousExecution: false });
```

### 获取文档信息（读操作，不需要 executeAsModal）

```js
const result = await batchPlay([{
  _obj: "get",
  _target: [
    { _ref: "property", _property: "numberOfLayers" },
    { _ref: "document", _enum: "ordinal", _value: "targetEnum" }
  ]
}], { synchronousExecution: false });
console.log(result[0].numberOfLayers);
```

## synchronousExecution 选项

```js
// 异步执行（推荐）
await batchPlay([...], { synchronousExecution: false });

// 同步执行（某些操作需要，但会阻塞 UI）
batchPlay([...], { synchronousExecution: true });
```

大多数情况用 `false`，只有在需要立即获取结果且操作极快时才用 `true`。

## Action Descriptor 数据类型

| 类型 | 写法 | 示例 |
|------|------|------|
| 枚举值 | `{ _enum: "类型", _value: "值" }` | `{ _enum: "blendMode", _value: "normal" }` |
| 单位值 | `{ _unit: "单位", _value: 数值 }` | `{ _unit: "pixelsUnit", _value: 10 }` |
| 引用 | `{ _ref: "类型", ... }` | `{ _ref: "layer", _id: 123 }` |
| 类对象 | `{ _obj: "类型", ... }` | `{ _obj: "RGBColor", red: 255, ... }` |
| 列表 | `[item1, item2]` | `[{ _ref: "layer" }]` |

## 注意事项

- **必须在 executeAsModal 中调用**（写操作），读操作可以在外部调用
- 错误信息通常不友好，调试时多用 `console.log(result)` 查看返回值
- 操作名称（`_obj` 的值）区分大小写
- 推荐先用高级 API，只有高级 API 不够用时才用 batchPlay

## 参考

- [[executeAsModal-pattern]] — batchPlay 必须在其中执行
- [[high-level-vs-batchplay]] — 何时选择 batchPlay vs 高级 API
- refs: `ps_reference/media__batchplay.md`
