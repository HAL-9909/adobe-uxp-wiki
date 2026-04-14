---
title: "border bottom color"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-css/Styles/border-bottom-color/"
summary: "Specifies the top border color for an element. Supported color formats are as follows:"
tags: ["reference-css", "Styles", "border-bottom-color", "Spectrum", "Color", "CSS"]
confidence: high
---

# reference-css › Styles › border-bottom-color
Specifies the top border color for an element. Supported color formats are as follows:
  * Named Colors (See )
  * Hex colors
  * RGB and RGBA colors
  * HSL and HSLA colors

 **See**
  *
  *

 **Example**

    .someElement {
        border-style: solid;
        border-bottom-color: blue;
    }
## Quirks and Exceptions
  * Not all Spectrum UXP components allow color overrides.
  * When specifying a border color, the border must also include a border style.
  * Borders can only support a single color; the last specified border color will take precedence.

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-css/Styles/border-bottom-color.md)
