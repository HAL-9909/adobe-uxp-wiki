---
title: "LayerCompRecaptureOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/layercomprecaptureoptions/"
summary: "An object literal can be constructed with any of the following properties and passed to LayerComp.recapture. As a type, LayerCompRecaptureOptions can be used in Typescript development."
tags: ["objects", "options", "layercomprecaptureoptions", "Layer", "Document", "clipboard"]
confidence: high
---

# LayerCompRecaptureOptions
An object literal can be constructed with any of the following properties and passed to [LayerComp.recapture](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layercomp/#recapture). As a type, `LayerCompRecaptureOptions` can be used in Typescript development.

    const options = { visibility: true, position: true };
    await require('photoshop').app.activeDocument.layerComps.add(options);

    const options = { visibility: true, position: true };
    await require('photoshop').app.activeDocument.layerComps.add(options);
Name| Type| Default| Min Version| Description
---|---|---|---|---
appearance
|
 _boolean_
|
false
|
24.0
|
Update the recorded state of the layers' effects.
childComp
|
 _boolean_
|
false
|
24.0
|
Update the recorded state of any Layer Comps contained in the recorded layers' Smart Objects.
position
|
 _boolean_
|
false
|
24.0
|
Update the recorded state of the layers' position.
visibility
|
 _boolean_
|
false
|
24.0
|
Update the recorded state of the layers' visibility.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/options/layercomprecaptureoptions.md)
