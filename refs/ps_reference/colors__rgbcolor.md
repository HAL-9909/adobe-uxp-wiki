---
title: "RGBColor"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/colors/rgbcolor/"
summary: "RGBColor 定义 RGB 颜色模型，用于 SolidColor 对象。包含 red、green、blue（0-255）和 hexValue（十六进制字符串）属性，注意不支持 32 位每通道，颜色值会被舍入到 16 位范围。"
tags: ["colors", "RGBColor", "SolidColor", "color-model", "RGB", "hexValue"]
confidence: high
---

# RGBColor
Defines an RGB color, used in [SolidColor](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/solidcolor/) object.
Please note: RGB with 32 bits per channels is not currently supported. Color values will be rounded to the nearest range valid for RGB with 16 bits per channel.
## Properties
Name| Type| Access| Default| Range| Min Version| Description
---|---|---|---|---|---|---
blue
|
 _number_
|
R W
|
255
|
0..255
|
23.0
|
The blue color value.
green
|
 _number_
|
R W
|
255
|
0..255
|
23.0
|
The green color value.
hexValue
|
 _string_
|
R W
|
"FFFFFF"
|
-
|
23.0
|
The hexadecimal representation of the color. Ex. returns _FF9801_ , but accepts _#ff9801_ or _FF9801_.
red
|
 _number_
|
R W
|
255
|
0..255
|
23.0
|
The red color value.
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
The class name of the referenced object: _"RGBColor"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 9/29/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/colors/rgbcolor.md)
