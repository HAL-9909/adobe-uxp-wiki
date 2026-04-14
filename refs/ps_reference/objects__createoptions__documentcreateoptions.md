---
title: "DocumentCreateOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/documentcreateoptions/"
summary: "DocumentCreateOptions 定义创建新文档的选项对象。包含 name、width、height、resolution、mode、depth、fill、fillColor、profile、preset、presetJSON 等属性，用于 Photoshop.createDocument 方法。"
tags: ["objects", "DocumentCreateOptions", "createDocument", "width", "height", "resolution", "mode", "preset", "profile"]
confidence: high
---

# DocumentCreateOptions
An object literal can be constructed with any of the following properties and passed to [Photoshop.createDocument](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/photoshop/#createdocument). As a type, `DocumentCreateOptions` can be used in Typescript development.

    const options = { name: "Web mockup", preset: "Web Large" };
    require('photoshop').app.createDocument(options);
Name| Type| Default| Range| Min Version| Description
---|---|---|---|---|---
depth
|
 _number_
|
8
|
[8,16,32]
|
22.5
|
Bit depth
fill
|
|
-
|
-
|
22.5
|
Fill color of the document.
fillColor
|
|
-
|
-
|
23.0
|
Custom fill color of the document.
height
|
 _number_
|
-
|
-
|
22.5
|
Height of image in pixels.
mode
|
|
-
|
-
|
22.5
|
ImageMode class.
name
|
 _string_
|
-
|
-
|
22.5
|
The name to give the new document.
pixelScaleFactor
|
 _number_
|
-
|
-
|
22.5
|
Pixel Scale Factor.
preset
|
 _string_
|
-
|
-
|
22.5
|
Preset.
presetJSON
|
 _string_
|
-
|
-
|
22.5
|
JSON Preset, requires JSONified string.
profile
|
 _string_
|
-
|
-
|
22.5
|
Color Profile using profile name.
resolution
|
 _number_
|
-
|
-
|
22.5
|
Resolution of image.
width
|
 _number_
|
-
|
-
|
22.5
|
Width of image in pixels.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 10/14/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/createoptions/documentcreateoptions.md)
