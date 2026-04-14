---
title: "PathItem"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/"
summary: "A path or drawing object, such as the outline of a shape or a straight or curved line, which contains sub paths defining its geometry."
tags: ["classes", "pathitem", "batchPlay", "Layer", "Document", "Color"]
confidence: high
---

# PathItem
A path or drawing object, such as the outline of a shape or a straight or curved line, which contains sub paths defining its geometry.
Access through the collection in the [Document.pathItems](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#pathitems) property. For example, this selects a named path item:

    const currentPathItem = app.activeDocument.pathItems.getByName("myPath");
    currentPathItem.select()
Create these objects by passing a set of SubPathInfo objects to the [PathItems.add](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitems/#add)() method. This method creates a [SubPathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/) object for each [SubPathInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathinfo/) object, and creates and returns a new [PathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/) object for the path represented by all of the subpaths.
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
docId
|
 _number_
|
R
|
23.3
|
The ID of the document of this pathItem.
id
|
 _number_
|
R
|
23.3
|
For use with batchPlay operations. This pathItem ID, along with its document ID can be used to represent this pathItem for the lifetime of this document.
kind
|
|
R W
|
23.3
|
The specific kind of path.
name
|
 _string_
|
R W
|
23.3
|
Name of this path
parent
|
|
R
|
23.3
|
The document in which the path resides.
subPathItems
|
|
R
|
23.3
|
The contained [SubPathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/)s in this path.
typename
|
 _string_
|
R
|
23.3
|
The class name of the referenced object: _"PathItem"_.
## Methods
### deselect
23.3
 _Promise_
Deselects this `pathItem` object.
### duplicate
23.3
 _Promise_
Duplicates the `pathItem` object with the new name, returning the duplicate.
#### Parameters
Name| Type
---|---
`name?`
|
 _string_
### fillPath
23.3
 _Promise_
Fills the area enclosed by this path.
`opacity` is a percentage, in the `[0.0 ... 100.0]` range.
`feather` is in pixels, in the `[0.0 ... 250.0]` range.
If `wholePath` is true, all subpaths are used when doing the fill.
#### Parameters
Name| Type| Default value
---|---|---
`fillColor?`
|
|
-
`mode?`
|
|
-
`opacity`
|
 _number_
|
100.0
`preserveTransparency`
|
 _boolean_
|
false
`feather`
|
 _number_
|
0.0
`wholePath`
|
 _boolean_
|
true
`antiAlias`
|
 _boolean_
|
true
### makeClippingPath
23.3
 _Promise_
Makes this the clipping path for this document.
`flatness` tells the PostScript printer how to approximate curves in the path.
#### Parameters
Name| Type
---|---
`flatness?`
|
 _number_
### makeSelection
23.3
 _Promise_
Makes a selection object whose border is this path.
`feather` is in pixels, in the range [0.0...250.0]
`operation`, by default, is `SelectionType.REPLACE`
#### Parameters
Name| Type
---|---
`feather?`
|
 _number_
`antiAlias?`
|
 _boolean_
`operation?`
|
### remove
23.3
 _Promise_
Deletes this object.
### select
23.3
 _Promise_
Makes this the active or selected `PathItem` object.
### strokePath
23.3
 _Promise_
Strokes the path with the specified tool
`tool` is optional, and by default will use `ToolType.PENCIL`
`simulatePressure` is false by default.
If the tool is `ToolType.CLONESTAMP` or `ToolType.HEALINGBRUSH`, `sourceOrigin` must be provided as a an object with x and y properties (in pixels) to indicate the location of the stroke source. `sourceLayer` is optional, and by default will use the active layer in the document.
#### Parameters
Name| Type| Default value
---|---|---
`tool`
|
|
-
`simulatePressure`
|
 _boolean_
|
false
`sourceOrigin?`
|
 _object_
|
-
`sourceOrigin.x`
|
 _number_
|
-
`sourceOrigin.y`
|
 _number_
|
-
`sourceLayer?`
|
|
-
[![Barkin Aygun](https://github.com/baaygun.png)![Heewoo Ahn](https://github.com/heewooa.png)Last updated 4/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/pathitem.md)
