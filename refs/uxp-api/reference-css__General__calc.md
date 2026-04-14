---
title: "calc"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-css/General/calc/"
summary: "You can use calc to evaluate arbitrary expressions in the context of a CSS style rule."
tags: ["reference-css", "General", "calc", "CSS", "clipboard"]
confidence: high
---

# reference-css › General › calc
You can use `calc` to evaluate arbitrary expressions in the context of a CSS style rule.
**See** :
**Example**

    .someElement {
        width: calc(100vh - 50px);
    }
## Quirks and Exceptions
  * `calc` works for length values, not colors. However, you _can_ use `calc` for the numeric portions of an `rgb()` color.

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-css/General/calc.md)
