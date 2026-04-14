---
title: "CMYKColor"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/colors/cmykcolor/"
summary: "CMYKColor 定义 CMYK 颜色模型，用于 SolidColor 对象。包含 cyan、magenta、yellow、black 四个百分比属性（范围 0-100），以及只读的 typename 属性。Photoshop 24.2 修复了 getter 返回值问题。"
tags: ["colors", "CMYKColor", "SolidColor", "color-model", "CMYK"]
confidence: high
---

# CMYKColor
Defines a CMYK color, used in [SolidColor](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/solidcolor/) object.
**_Fixes in Photoshop 24.2:_**
  *  _Getter now will return number instead of`undefined`_
  *  _Value used in setter is now respected when passed to Photoshop_

## Properties
Name| Type| Access| Default| Range| Min Version| Description
---|---|---|---|---|---|---
black
|
 _number_
|
R W
|
0
|
0.0..100.0
|
23.0
|
The black color value, as percentage.
cyan
|
 _number_
|
R W
|
0
|
0.0..100.0
|
23.0
|
The cyan color value, as percentage.
magenta
|
 _number_
|
R W
|
0
|
0.0..100.0
|
23.0
|
The magenta color value, as percentage.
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
The class name of the referenced object: _"CMYKColor"_.
yellow
|
 _number_
|
R W
|
0
|
0.0..100.0
|
23.0
|
The yellow color value, as percentage.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 9/29/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/colors/cmykcolor.md)
