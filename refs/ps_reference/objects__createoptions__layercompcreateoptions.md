---
title: "LayerCompCreateOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/layercompcreateoptions/"
summary: "LayerCompCreateOptions 定义创建图层合并的选项对象。包含 name、comment、visibility（记录可见性）、position（记录位置）、appearance（记录效果）、childComp 等属性，用于 LayerComps.add 方法。"
tags: ["objects", "LayerCompCreateOptions", "LayerComps", "visibility", "position", "appearance", "childComp", "comment"]
confidence: high
---

# LayerCompCreateOptions
An object literal can be constructed with any of the following properties and passed to [LayerComps.add](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layercomps/#add). As a type, `LayerCompCreateOptions` can be used in Typescript development.

    const options = { name: "mockup", comment: "First attempt", visibility: true };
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
Record the state of the layers' effects.
childComp
|
 _boolean_
|
false
|
24.0
|
Record the state of any Layer Comps contained in the recorded layers' Smart Objects.
comment
|
 _string_
|
null
|
24.0
|
The comment appears in the Layer Comp Options dialog.
name
|
 _string_
|
-
|
24.0
|
The name shown in the Layer Comps panel. If no value is provided, then a name will be generated following the template, "Layer Comp #".
position
|
 _boolean_
|
true
|
24.0
|
Record the state of the layers' position.
visibility
|
 _boolean_
|
false
|
24.0
|
Record the state of the layers' visibility.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/createoptions/layercompcreateoptions.md)
