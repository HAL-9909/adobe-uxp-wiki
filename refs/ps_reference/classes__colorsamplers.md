---
title: "ColorSamplers"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/colorsamplers/"
summary: "A collections class allowing for array access into a document's ColorSamplers Access this collection through the Document.colorSamplers property."
tags: ["classes", "colorsamplers", "Document", "Color", "clipboard"]
confidence: high
---

# ColorSamplers
A collections class allowing for array access into a document's ColorSamplers
Access this collection through the [Document.colorSamplers](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#colorsamplers) property. For instance, the following adds a new colorSampler to the collection:

    const app = require("photoshop").app;
    app.activeDocument.colorSamplers.add({x: 20, y: 20});
A colorSampler can be access through the collection's `[index]` property, and then queried for its properties. For example, the following gets the first colorSampler in the collection, and then unpacks its `color` and `position` properties via a destructuring assignment to get the sampled color as a [SolidColor](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/solidcolor/) object and its current position as an `{x, y}` object:

    const cs = app.activeDocument.colorSamplers[0];
    const { color, position } = cs; // destructuring assignment
    console.log(color.rgb); // returns a SolidColor object:
                            // {red: 0, green: 255, blue: 0, model: ColorModel.RGB}
    console.log(position); // returns an object: {x: 20, y: 20}

To empty the colorSamplers collection, use the `removeAll()` method.

    app.activeDocument.colorSamplers.removeAll();
    app.activeDocument.colorSamplers.length; // returns 0
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
length
|
 _number_
|
R
|
24.0
|
Number of [ColorSampler](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/colorsampler/) elements in this collection. ```javascript // A new document starts with no colorSamplers app.activeDocument.colorSamplers.length; // returns 0 ```
parent
|
Document
|
R
|
24.0
|
The owner [Document](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/) of this ColorSamplers collection.
## Methods
### add
24.0
Adds a [ColorSampler](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/colorsampler/) to the collection at the given `{x, y}` coordinates in pixels.

    app.activeDocument.colorSamplers.add({x: 20, y: 20});
    app.activeDocument.colorSamplers.length; // returns 1
#### Parameters
Name| Type
---|---
`position`
|
 _object_
`position.x`
|
 _number_
`position.y`
|
 _number_
### removeAll
24.0
 _void_
Removes all ColorSampler instances from this collection.

    app.activeDocument.colorSamplers.removeAll();
    app.activeDocument.colorSamplers.length; // returns 0
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/colorsamplers.md)
