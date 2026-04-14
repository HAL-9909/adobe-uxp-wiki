---
title: "GIFSaveOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/saveoptions/gifsaveoptions/"
summary: "Name| Type| Access| Min Version| Description"
tags: ["objects", "saveoptions", "gifsaveoptions", "Color"]
confidence: high
---

# GIFSaveOptions
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
colors
|
 _number_
|
R W
|
22.5
|
The number of palette colors. Valid only when palette is: Palette.LOCALADAPTIVE, LOCALPERCEPTUAL, LOCALSELECTIVE, MACOSPALETTE, UNIFORM, WEBPALETTE; or WINDOWSPALETTE
dither
|
|
R W
|
22.5
|
The dither type.
ditherAmount
|
 _number_
|
R W
|
22.5
|
The amount of dither. Valid only when dither = Dither.DIFFUSION.
forced
|
|
R W
|
22.5
|
The type of colors to force into the color palette.
interlaced
|
 _boolean_
|
R W
|
22.5
|
True if rows should be interlaced.
matte
|
|
R W
|
22.5
|
The color to use to fill anti-aliased edges adjacent to transparent areas of the image. When transparency is turned off for an image, the matte color is applied to transparent areas.
palette
|
|
R W
|
22.5
|
The type of palette to use.
preserveExactColors
|
 _boolean_
|
R W
|
22.5
|
True to protect colors in the image that contain entries in the color table from being dithered. Valid only when dither = DITHER.DIFFUSION
transparency
|
 _boolean_
|
R W
|
22.5
|
True to preserve transparent areas of the image during conversion to GIF format.
typename
|
 _string_
|
R
|
22.5
|
The class name of the referenced object: _"GIFSaveOptions"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 10/14/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/saveoptions/gifsaveoptions.md)
