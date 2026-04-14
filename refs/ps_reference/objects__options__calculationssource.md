---
title: "CalculationsSource"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/calculationssource/"
summary: "Reference for sources (source1, source2, mask) to be used in CalculationsOptions. Name| Type| Default| Min Version| Description"
tags: ["objects", "options", "calculationssource", "Layer", "Channel"]
confidence: high
---

# CalculationsSource
Reference for sources (source1, source2, mask) to be used in [CalculationsOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/calculationsoptions/).
Name| Type| Default| Min Version| Description
---|---|---|---|---
channel
|
|
-
|
24.5
|
The channel used as a source: either a Channel instance or one of the Constants.CalculationsChannel values.
document
|
|
-
|
24.5
|
The document used as a source
invert
|
 _boolean_
|
false
|
24.5
|
Whether to invert the source or not
layer
|
CalculationsLayerType
|
-
|
24.5
|
Either a layer or the pseudo-layer that represents the merged result of all layers, the constant Constants.CalculationsLayer.MERGED.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/options/calculationssource.md)
