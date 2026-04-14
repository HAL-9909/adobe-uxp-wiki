---
title: "LayerComp"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layercomp/"
summary: "Represents a single layer comp in the document."
tags: ["classes", "layercomp", "batchPlay", "Layer", "Document", "async"]
confidence: high
---

# LayerComp
Represents a single layer comp in the document.
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
appearance
|
 _boolean_
|
R W
|
24.0
|
If true, the layer comp will remember the layers' appearance (layer style) settings.
childComp
|
 _boolean_
|
R W
|
24.0
|
If true, the layer comp will remember which of the Smart Object's layer comps are set in the Properties panel.
comment
|
 _string_
|
R W
|
24.0
|
The description of the layer comp.
docId
|
 _number_
|
R
|
24.0
|
The ID of the document of this layer comp.
id
|
 _number_
|
R
|
24.0
|
For use with batchPlay operations. This layer comp ID, along with its document ID can be used to represent this layer comp for the lifetime of this document or the layer comp.
name
|
 _string_
|
R W
|
24.0
|
The name of the layer comp.
parent
|
|
R
|
24.0
|
Owner document of this layer comp
position
|
 _boolean_
|
R W
|
24.0
|
If true, the layer comp will remember layers' positions.
selected
|
 _boolean_
|
R
|
24.0
|
If true, the layer comp is currently selected in the Layer Comps panel. Note: selected does not mean that this layer comp is applied to document.
typename
|
 _string_
|
R
|
24.0
|
The class name of the referenced LayerComp object
visibility
|
 _boolean_
|
R W
|
24.0
|
If true, the layer comp will remember layers' visibilities.
## Methods
### apply
24.0
 **async** : _Promise_
Applies the layer comp to the document.
### duplicate
24.0
 **async** : _Promise_
Duplicates this layer comp
### recapture
24.0
 **async** : _Promise_
Updates the recorded states of the layers for this layer comp.
With no arguments, the update applies to all layers and all properties supported by this layer comp.

    app.activeDocument.layerComps[0].recapture();
### remove
24.0
 **async** : _Promise_
Deletes this object from document.
### resetLayerComp
24.0
 **async** : _Promise_
Resets the layer comp state to the document state.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/layercomp.md)
