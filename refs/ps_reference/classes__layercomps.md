---
title: "LayerComps"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layercomps/"
summary: "A collections class allowing for array access into a document's Layer Comps Access this collection through Document.layerComps property. For example, following adds a new Layer Comp to the collection:"
tags: ["classes", "layercomps", "Layer", "Document", "Promise", "clipboard"]
confidence: high
---

# LayerComps
A collections class allowing for array access into a document's Layer Comps
Access this collection through [Document.layerComps](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#layercomps) property. For example, following adds a new Layer Comp to the collection:

    const comp = await app.activeDocument.layerComps.add();
## Indexable
▪ [index: _number_ ]: [_LayerComp_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layercomp/)
Used to access the Layer Comp in the collection
Access this collection through [Document.layerComps](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#layercomps) property. For example, following adds a new Layer Comp to the collection:

    const comp = await app.activeDocument.layerComps.add();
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
Number of [LayerComp](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layercomp/) elements in this collection
parent
|
|
R
|
24.0
|
The owner document of this Layer comp collection
typename
|
 _string_
|
R
|
24.0
|
The name for this object collection: LayerComps
## Methods
### add
24.0
 _Promise_
Adds a Layer Comp to the document's collection. If no options are given, only visibility will be recorded.
Note: This command will fail if the document is flat, that is, only a Background and no other layers.
#### Parameters
Name| Type| Default value| Description
---|---|---|---
`options`
|
|
{}
|
An optional object literal containing key/value pairs as described by [LayerCompCreateOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/layercompcreateoptions/) `javascript const options = { name: "mockup", comment: "First attempt", visibility: true, position: true }; await require('photoshop').app.activeDocument.layerComps.add(options); `
### getAllByName
24.0
[ _LayerComp_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layercomp/)[]
Get all Layer Comps by name
#### Parameters
Name| Type
---|---
`name`
|
 _string_
### removeAll
24.0
 _Promise_
Clears all Layer Comps from this collection
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/layercomps.md)
