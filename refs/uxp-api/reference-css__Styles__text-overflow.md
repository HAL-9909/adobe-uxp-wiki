---
title: "text overflow"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-css/Styles/text-overflow/"
summary: "Determines if an ellipsis should be shown when text is clipped. Supports clip (default) and ellipsis."
tags: ["reference-css", "Styles", "text-overflow", "Spectrum", "CSS", "clipboard"]
confidence: high
---

# reference-css › Styles › text-overflow
Determines if an ellipsis should be shown when text is clipped. Supports `clip` (default) and `ellipsis`.
 **See** :
**Example**

    .someElement {
        overflow: hidden;
        white-space: nowrap;
        text-overflow: ellipsis;
    }
## Quirks and Exceptions
  * Text edit fields do not support adding an ellipsis.
  * Not all Spectrum UXP components support adding an ellipsis.

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-css/Styles/text-overflow.md)
