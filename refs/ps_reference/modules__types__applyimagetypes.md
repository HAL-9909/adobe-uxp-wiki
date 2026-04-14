---
title: "ApplyImageTypes"
type: api-reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/types/applyimagetypes/"
module: ps_reference
tags: ["modules", "types", "applyimagetypes", "ApplyImageOptions", "ApplyImageSource", "ApplyImageChannelType", "ApplyImageLayerType"]
summary: "ApplyImageTypes 定义用于 Layer.applyImage 操作的类型别名。包含 ApplyImageChannelType（支持 ComponentChannel、AlphaChannel、RGB、CMYK、LAB、SELECTION、TRANSPARENCY）和 ApplyImageLayerType（Layer 或 MERGED）两个类型别名。"
confidence: high
---

# ApplyImageTypes
## Interfaces
  * [ApplyImageOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/applyimageoptions/)
  * [ApplyImageSource](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/applyimagesource/)

## Type aliases
### ApplyImageChannelType
Ƭ **ApplyImageChannelType** : ComponentChannel | AlphaChannel | [_RGB_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/#rgb) | [_CMYK_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/#cmyk) | [_LAB_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/#lab) | [_SELECTION_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/#selection) | [_TRANSPARENCY_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/#transparency)
Type for the Channel choice in [ApplyImageSource](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/applyimagesource/)
### ApplyImageLayerType
Ƭ **ApplyImageLayerType** : [_Layer_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/) | [_MERGED_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/#merged)
Type for the Layer choice in [ApplyImageSource](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/applyimagesource/). Select [ApplyImageLayer.MERGED](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/#applyimagelayer) to use the pixels from a merged or flattened version of the document.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/modules/types/applyimagetypes.md)