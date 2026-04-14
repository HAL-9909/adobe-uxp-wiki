---
title: "CalculationsOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/calculationsoptions/"
summary: "An object literal can be constructed with the following properties and passed to Document.calculations. As a type, CalculationsOptions can be used in Typescript development."
tags: ["objects", "options", "calculationsoptions", "Layer", "Document", "Channel"]
confidence: high
---

# CalculationsOptions
An object literal can be constructed with the following properties and passed to [Document.calculations](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#calculations). As a type, `CalculationsOptions` can be used in Typescript development.

    const options = {
        source1: {
            document: doc,
            layer: doc.layers[0],
            channel: CalculationsChannel.GRAY
            invert: true
        },
        source2: {
            document: doc,
            layer: CalculationsLayer.MERGED,
            channel: doc.channels[2]
        },
        blending: CalculationsBlendMode.DARKEN,
        opacity: 50,
        result: CalculationsResult.NEWCHANNEL
    };
    await require('photoshop').app.activeDocument.calculations(options);

Name| Type| Default| Range| Min Version| Description
---|---|---|---|---|---
blending
|
|
MULTIPLY
|
-
|
24.5
|
The blend mode used to merge "Source 1" and "Source 2" together. "Source 1" will be rendered above "Source 2"
mask
|
|
-
|
-
|
24.5
|
The Mask reference to be used in the Calculations operation
opacity
|
 _number_
|
100
|
0..100
|
24.5
|
The opacity used for "Source 1" when merged with "Source 2".
result
|
|
-
|
-
|
24.5
|
Where to output the result of the Calculations operation
source1
|
|
-
|
-
|
24.5
|
The "Source 1" reference to be used in the Calculations operation. "Source 1" will be rendered above "Source 2"
source2
|
|
-
|
-
|
24.5
|
The "Source 2" reference to be used in the Calculations operation
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/options/calculationsoptions.md)
