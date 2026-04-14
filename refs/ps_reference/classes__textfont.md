---
title: "TextFont"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/textfont/"
summary: "Describes a font that is available to the application. Access this object in the Photoshop.fonts collection."
tags: ["classes", "textfont", "clipboard"]
confidence: high
---

# TextFont
Describes a font that is available to the application. Access this object in the [Photoshop.fonts](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/photoshop/#fonts) collection.

    const arialMTFont = require('photoshop').app.fonts.getByName("ArialMT");
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
family
|
 _string_
|
R
|
23.0
|
The font family.
name
|
 _string_
|
R
|
23.0
|
The name of the font.
parent
|
|
R
|
23.0
|
The containing application.
postScriptName
|
 _string_
|
R
|
23.0
|
The PostScript name of the font.
style
|
 _string_
|
R
|
23.0
|
The font style.
typename
|
 _string_
|
R
|
23.0
|
The class name of the referenced object: _"TextFont"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 9/29/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/textfont.md)
