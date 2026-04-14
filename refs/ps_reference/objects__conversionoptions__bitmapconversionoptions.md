---
title: "BitmapConversionOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/conversionoptions/bitmapconversionoptions/"
summary: "BitmapConversionOptions 定义将图像转换为位图模式的选项。包含 method（转换方法）、resolution（输出分辨率）、angle、frequency、shape、patternName 等属性，用于 Document.changeMode 的 BITMAP 模式转换。"
tags: ["objects", "BitmapConversionOptions", "changeMode", "BitmapConversionType", "halftone", "resolution", "angle", "frequency"]
confidence: high
---

# BitmapConversionOptions
Options for converting an image to bitmap mode, using [Document.changeMode](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#changemode) with `ChangeMode.BITMAP`.
## Properties
Name| Type| Access| Default| Range| Min Version| Description
---|---|---|---|---|---|---
angle
|
 _number_
|
R W
|
-
|
-180...180
|
23.0
|
The angle (in degrees) at which to orient individual dots. See shape property below. Valid only when the method property is set to `BitmapConversionType.HALFTONESCREEN`.
frequency
|
 _number_
|
R W
|
-
|
1.0..999.99
|
23.0
|
The number of dots (per inch) to use. Valid only when the method property is set to `BitmapConversionType.HALFTONESCREEN`.
method
|
|
R W
|
DIFFUSIONDITHER
|
-
|
23.0
|
The conversion method.
patternName
|
 _string_
|
R W
|
|
-
|
23.0
|
The name of the pattern to use. Valid only when the method property is set to BitmapConversionType.CUSTOMPATTERN.
resolution
|
 _number_
|
R W
|
72
|
-
|
23.0
|
The output resolution (in pixels per inch).
shape
|
|
R W
|
-
|
-
|
23.0
|
The dot shape. Valid only when the method property is set to BitmapConversionType.HALFTONESCREEN.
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
The class name of the referenced object: _"BitmapConversionOptions"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 10/14/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/conversionoptions/bitmapconversionoptions.md)
