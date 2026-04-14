---
title: "BMPSaveOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/saveoptions/bmpsaveoptions/"
summary: "Options for saving a document in BMP format using the Document.saveAs method"
tags: ["objects", "saveoptions", "bmpsaveoptions", "Document", "Channel"]
confidence: high
---

# BMPSaveOptions
Options for saving a document in BMP format using the [Document.saveAs](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#saveas) method
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
alphaChannels
|
 _boolean_
|
R W
|
22.5
|
True to save the alpha channels.
depth
|
|
R W
|
22.5
|
The number of bits per channel.
flipRowOrder
|
 _boolean_
|
R W
|
22.5
|
True to write the image from top to bottom, available only when osType is OperatingSystem.WINDOWS
osType
|
|
R W
|
22.5
|
The target OS.
rleCompression
|
 _boolean_
|
R W
|
22.5
|
True to use RLE compression
typename
|
 _string_
|
R
|
22.5
|
The class name of the referenced object: _"BMPSaveOptions"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 10/14/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/saveoptions/bmpsaveoptions.md)
