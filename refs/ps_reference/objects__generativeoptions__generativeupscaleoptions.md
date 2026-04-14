---
title: "GenerativeUpscaleOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/generativeoptions/generativeupscaleoptions/"
summary: "GenerativeUpscaleOptions 定义 AI 超分辨率放大的选项对象。包含 scale 属性（必须为 2 或 4），用于 Document.generativeUpscale 方法；目前 Firefly 模型仅支持 scale 选项。"
tags: ["objects", "GenerativeUpscaleOptions", "generativeUpscale", "scale", "Firefly", "AI", "upscaling"]
confidence: high
---

# GenerativeUpscaleOptions
Options for [Document.generativeUpscale](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#generativeupscale)(). Different models may support different options. At this time, Firefly only supports scale.
Name| Type| Min Version| Description
---|---|---|---
scale
|
 _number_
|
27.2
|
Scale factor for upscaling. Must be 2 or 4.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/generativeoptions/generativeupscaleoptions.md)
