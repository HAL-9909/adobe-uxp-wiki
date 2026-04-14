---
title: "PixelLayerCreateOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/pixellayercreateoptions/"
summary: "PixelLayerCreateOptions 定义创建像素图层的选项对象。包含 name、blendMode、opacity、color、fillNeutral（是否用中性色填充）、group 等属性，用于 Document.createLayer 方法。"
tags: ["objects", "PixelLayerCreateOptions", "createLayer", "blendMode", "opacity", "fillNeutral", "name", "color"]
confidence: high
---

# PixelLayerCreateOptions
An object literal can be constructed with any of the following properties and passed to [Document.createLayer](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#createlayer). As a type, `PixelLayerCreateOptions` can be used in Typescript development.

    const options = { name: "myLayer", opacity: 80, blendMode: constants.BlendMode.COLORDODGE };
    await require('photoshop').app.activeDocument.createLayer(options);
Name| Type| Default| Min Version| Description
---|---|---|---|---
blendMode
|
|
NORMAL
|
22.5
|
Blend mode of the newly created layer or group.
color
|
|
NONE
|
22.5
|
Label color of the newly created layer or group.
fillNeutral
|
 _boolean_
|
false
|
22.5
|
Whether to fill the layer with a neutral color when applying Blend Mode.
group
|
 _boolean_
|
false
|
22.5
|
Whether to use previous layer to create clipping mask.
 ~~mode~~
|
|
NORMAL
|
22.5
|
Deprecated, please use `blendMode` above as it will override this value.
name
|
 _string_
|
-
|
22.5
|
Name of the newly created layer. If no value is provided, then a name will be generated following the template, "Layer #".
opacity
|
 _number_
|
100
|
22.5
|
Opacity of the newly created layer or group.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/createoptions/pixellayercreateoptions.md)
