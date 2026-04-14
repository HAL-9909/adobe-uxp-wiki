---
title: "JPEGSaveOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/saveoptions/jpegsaveoptions/"
summary: "Name| Type| Access| Default| Range| Min Version| Description"
tags: ["objects", "saveoptions", "jpegsaveoptions", "Color"]
confidence: high
---

# JPEGSaveOptions
## Properties
Name| Type| Access| Default| Range| Min Version| Description
---|---|---|---|---|---|---
color
|
|
R W
|
-
|
-
|
22.5
|
A custom color to use to fill anti-aliased edges adjacent to transparent areas of the image. Mutually exclusive with 'matteColor'.
customMatte
|
|
R W
|
-
|
-
|
22.5
|
Custom matting color; overrides matteColor
embedColorProfile
|
 _boolean_
|
R W
|
-
|
-
|
22.5
|
False to skip embedding the color profile in the document
formatOptions
|
|
R W
|
STANDARDBASELINE
|
-
|
22.5
|
The JPEG format option to use.
matteColor
|
|
R W
|
-
|
-
|
22.5
|
The color to use to fill anti-aliased edges adjacent to transparent areas of the image. Mutually exclusive with 'color'.
quality
|
 _number_
|
R W
|
8
|
0...12
|
22.5
|
The image quality setting to use; affects file size and compression.
scans
|
 _number_
|
R W
|
3
|
3...5
|
22.5
|
The number of scans to incrementally display the image on the page. formatOptions must be JPEGFormatOptions.PROGRESSIVE.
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
22.5
|
The class name of the referenced object: _"JPEGSaveOptions"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 10/14/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/saveoptions/jpegsaveoptions.md)
