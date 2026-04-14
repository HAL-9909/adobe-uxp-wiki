---
title: "LabColor"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/colors/labcolor/"
summary: "LabColor 定义 L*a*b* 颜色模型，用于 SolidColor 对象。包含 l（0-100）、a（-128 到 127）、b（-128 到 127）三个属性，以及只读的 typename 属性。"
tags: ["colors", "LabColor", "SolidColor", "color-model", "Lab"]
confidence: high
---

# LabColor
Defines a L*a*b* color, used in [SolidColor](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/solidcolor/) object.
## Properties
Name| Type| Access| Default| Range| Min Version| Description
---|---|---|---|---|---|---
a
|
 _number_
|
R W
|
0
|
-128..127
|
23.0
|
The a-value.
b
|
 _number_
|
R W
|
0
|
-128..127
|
23.0
|
The b-value.
l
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
The L-value.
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
The class name of the referenced object: _"LabColor"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 9/29/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/colors/labcolor.md)
