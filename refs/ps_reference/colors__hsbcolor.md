---
title: "HSBColor"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/colors/hsbcolor/"
summary: "HSBColor 定义 HSB（色相/饱和度/亮度）颜色模型，用于 SolidColor 对象。包含 hue（0-360）、saturation（0-100）、brightness（0-100）三个属性，以及只读的 typename 属性。"
tags: ["colors", "HSBColor", "SolidColor", "color-model", "HSB"]
confidence: high
---

# HSBColor
Defines an HSB color, used in [SolidColor](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/solidcolor/) object.
## Properties
Name| Type| Access| Default| Range| Min Version| Description
---|---|---|---|---|---|---
brightness
|
 _number_
|
R W
|
100
|
0..100
|
23.0
|
The brightness value.
hue
|
 _number_
|
R W
|
360
|
0..360
|
23.0
|
The hue value.
saturation
|
 _number_
|
R W
|
0
|
0..100
|
23.0
|
The saturation value.
typename
|
 _string_
|
R
|
-
|
-
|
23.0
|
The class name of the referenced object: _"HSBColor"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 9/29/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/colors/hsbcolor.md)
