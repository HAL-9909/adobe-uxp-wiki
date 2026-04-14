---
title: "LayerTypes"
type: api-reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/types/layertypes/"
module: ps_reference
tags: ["modules", "types", "layertypes", "LayerCreateOptions", "PixelLayerCreateOptions", "GroupLayerCreateOptions", "TextLayerCreateOptions"]
summary: "LayerTypes 定义图层创建相关类型接口。包含 GroupLayerCreateOptions、PixelLayerCreateOptions、TextLayerCreateOptions 三个接口，以及将三者合并的 LayerCreateOptions 类型别名，用于 Document.createLayer 方法。"
confidence: high
---

# LayerTypes
## Interfaces
  * [GroupLayerCreateOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/grouplayercreateoptions/)
  * [PixelLayerCreateOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/pixellayercreateoptions/)
  * [TextLayerCreateOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/textlayercreateoptions/)

## Type aliases
### LayerCreateOptions
Ƭ **LayerCreateOptions** : [_PixelLayerCreateOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/pixellayercreateoptions/) | [_GroupLayerCreateOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/grouplayercreateoptions/) | [_TextLayerCreateOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/textlayercreateoptions/)
The options passed to [Document.createLayer](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#createlayer) may take any of the following forms:
  * PixelLayerCreateOptions
  * GroupLayerCreateOptions

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/modules/types/layertypes.md)