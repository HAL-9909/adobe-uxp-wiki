---
title: "TextFonts"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/textfonts/"
summary: "The collection of fonts available on your computer. Fonts are represented by TextFont objects. Access this object in the Photoshop.fonts property."
tags: ["classes", "textfonts"]
confidence: high
---

# TextFonts
The collection of fonts available on your computer. Fonts are represented by [TextFont](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/textfont/) objects. Access this object in the [Photoshop.fonts](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/photoshop/#fonts) property.
## Indexable
▪ [index: _number_ ]: [_TextFont_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/textfont/)
Used to access the text fonts in the collection.
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
length
|
 _number_
|
R
|
23.0
|
Number of [TextFont](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/textfont/) elements in this collection.
parent
|
|
R
|
23.0
|
The owner application of this TextFonts collection.
typename
|
 _string_
|
R
|
23.0
|
The name for this object collection: TextFonts.
## Methods
### getByName
23.0
Find the first font with the given PostScript name.
#### Parameters
Name| Type
---|---
`name`
|
 _string_
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/textfonts.md)
