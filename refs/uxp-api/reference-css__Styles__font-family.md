---
title: "font family"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-css/Styles/font-family/"
summary: "Sets the font family for a given element's text."
tags: ["reference-css", "Styles", "font-family", "Spectrum", "CSS", "clipboard"]
confidence: high
---

# reference-css › Styles › font-family
Sets the font family for a given element's text.
 **See** :
**Example**

    .someElement {
        font-family: Helvetica, Arial, 'Courier New';
    }
## Quirks and Exceptions
  * Does not support font families such as `monospace`, `serif` or `sans-serif`.
  * If one font can't be located, fallback fonts will be tried until one is found. If none are found, the system font of the host application is used instead.
  * By default, the font family used is the host's font. In general you should avoid specifying a font family if you're trying to get the default look and feel.
  * Text edit fields do not support overriding the font family.
  * Not all Spectrum UXP components support overriding the font family.

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-css/Styles/font-family.md)
