---
title: "GroupLayerCreateOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/grouplayercreateoptions/"
summary: "GroupLayerCreateOptions 定义创建图层组的选项对象。包含 name、blendMode、opacity、color、fromLayers（将现有图层放入组）、group 等属性，用于 Document.createLayerGroup 方法。"
tags: ["objects", "GroupLayerCreateOptions", "createLayerGroup", "blendMode", "opacity", "fromLayers", "name", "color"]
confidence: high
---

# GroupLayerCreateOptions
An object literal can be constructed with any of the following properties and passed to [Document.createLayerGroup](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#createlayergroup). As a type, `GroupLayerCreateOptions` can be used in Typescript development.

    const options = { name: "myGroup", opacity: 50 };
    await require('photoshop').app.activeDocument.createLayerGroup(options);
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
fromLayers
|
[ _Layer_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/) | [_Layer_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/)[]
|
-
|
22.5
|
Layer(s) to populate the newly created group.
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
Name of the newly created layer group. If no value is provided, then a name will be generated following the template, "Group #".
opacity
|
 _number_
|
100
|
22.5
|
Opacity of the newly created layer or group.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 10/14/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/createoptions/grouplayercreateoptions.md)
