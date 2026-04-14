---
title: "Layers"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layers/"
summary: "A collections class allowing for array access into the applications list of layers on a document, while also providing familiar methods from ExtendScript, like getByName"
tags: ["classes", "layers", "Layer", "Document", "async", "Promise"]
confidence: high
---

# Layers
A collections class allowing for array access into the applications list of layers on a document, while also providing familiar methods from ExtendScript, like `getByName`

    // Iterate through all the top layers of frontmost document
    app.activeDocument.layers.forEach(h => console.log(h.name));
## Indexable
▪ [index: _number_ ]: [_Layer_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/)
Used to access the layers in the collection.

    // Iterate through all the top layers of frontmost document
    app.activeDocument.layers.forEach(h => console.log(h.name));
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
length
|
 _number_
|
R
|
22.5
|
Number of [Layer](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/) elements in this collection.
typename
|
 _string_
|
R
|
22.5
|
The name for this object collection: Layers.
## Methods
### add
22.5
 **async** : _Promise_
Create a new layer.

    let newDoc1 = await app.activeDocument.layers.add();
### getByName
22.5
Find the first layer with the matching name.
#### Parameters
Name| Type
---|---
`name`
|
 _string_
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/layers.md)
