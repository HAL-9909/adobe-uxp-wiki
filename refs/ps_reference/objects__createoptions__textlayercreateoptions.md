---
title: "TextLayerCreateOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/textlayercreateoptions/"
summary: "TextLayerCreateOptions 定义创建文本图层的选项对象。包含 name、contents（文本内容）、fontSize、fontName、position（插入坐标）、textColor、blendMode、opacity 等属性，用于 Document.createTextLayer 方法。"
tags: ["objects", "TextLayerCreateOptions", "createTextLayer", "contents", "fontSize", "fontName", "position", "textColor"]
confidence: high
---

# TextLayerCreateOptions
An object literal can be constructed with any of the following properties and passed to [Document.createTextLayer](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#createtextlayer). As a type, `TextLayerCreateOptions` can be used in Typescript development.
Note: When using the `position` option, keep in mind that the top-left corner of the text layer will vary based on the properties. When using the Text Tool, the click sets the bottom-left corner of the layer. The `position` option here uses that bottom-left corner. A value of `{x: 0, y: 0`}` will likely result in the new layer not appearing "on the canvas" since it landed just above at y of 0. For this reason, the default position is the center of the document.

    const options = {
      name: "myTextLayer",
      contents: "Hello, World!",
      fontSize: 24,
      position: {x: 200, y: 300}
    };
    await require('photoshop').app.activeDocument.createTextLayer(options);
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
contents
|
 _string_
|
"Lorem Ipsum"
|
24.2
|
Text content of the newly created text layer.
fontName
|
 _string_
|
"MyriadPro-Regular"
|
24.2
|
Font PostScript name of the newly created text layer.
fontSize
|
 _number_
|
12px
|
24.2
|
Font size of the newly created text layer in pixels.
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
position
|
|
document center
|
24.2
|
Insertion coordinates of the newly created text layer, in pixels
textColor
|
|
black
|
24.2
|
Text color of the newly created text layer.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/createoptions/textlayercreateoptions.md)
