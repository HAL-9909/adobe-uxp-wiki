---
title: "ColorSampler"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/colorsampler/"
summary: "Represents a ColorSampler object in the Photoshop DOM. ColorSamplers are created through the ColorSamplers collection via the ColorSamplers.add method:"
tags: ["classes", "colorsampler", "Document", "Color", "clipboard"]
confidence: high
---

# ColorSampler
Represents a ColorSampler object in the Photoshop DOM.
ColorSamplers are created through the [ColorSamplers](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/colorsamplers/) collection via the [ColorSamplers.add](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/colorsamplers/#add) method:

    const app = require("photoshop").app;
    app.activeDocument.colorSamplers.add({x: 100, y: 100});
Properties such as `color`, `position` and `parent` document can be then accessed on the ColorSampler instance:

    let cs = app.activeDocument.colorSamplers[0];
    console.log(cs.position);  // {x: 100, y: 100}
    console.log(cs.color.rgb); // SolidColor {red: 0, green: 255, blue: 0}
    console.log(cs.parent);    // Document
An existing ColorSampler instance can be moved to a different position:

    cs.move({x: 200, y: 200});
    console.log(cs.position);  // {x: 200, y: 200}
Or removed altogether from the document:

    cs.remove();
    console.log(app.activeDocument.colorSamplers.length); // 0
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
color
|
[ _SolidColor_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/solidcolor/) | [_NoColor_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/colors/nocolor/)
|
R
|
24.0
|
The color reading of this ColorSampler in its current position.
docId
|
 _number_
|
R
|
24.0
|
The ID of the Document of this ColorSampler.
parent
|
|
R
|
24.0
|
Owner document of this ColorSampler.
position
|
 _object_
|
R
|
24.0
|
The position of this ColorSampler.
typename
|
 _string_
|
R
|
24.0
|
The class name of the referenced object: _"ColorSampler"_.
## Methods
### move
24.0
 _void_
Moves the ColorSampler object to the given position
#### Parameters
Name| Type| Description
---|---|---
`position`
|
 _object_
|
Object literal with target coordinates in pixels `{x: number, y: number}`.
`position.x`
|
 _number_
|
-
`position.y`
|
 _number_
|
-
### remove
24.0
 _void_
Deletes the given ColorSampler object.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/colorsampler.md)
