---
title: "border style"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-css/Styles/border-style/"
summary: "Specifies the type of border to render. Value| Rendering"
tags: ["reference-css", "Styles", "border-style", "Spectrum", "CSS", "clipboard"]
confidence: high
---

# reference-css › Styles › border-style
Specifies the type of border to render.
Value| Rendering
---|---
`none`
|
No border
`solid`
|
A solid border
`dashed`
|
A dashed border
All other CSS border styles are treated as `solid`, including `hidden`.
 **See** :
**Example**

    .button {
        border-width: 2px;
        border-style: solid;
        border-color: white;
    }
## Quirks and Exceptions
  * Not all Spectrum UXP components allow border overrides.
  * Border styles do not work for specific sides; they can only be applied to the entire element.

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-css/Styles/border-style.md)
