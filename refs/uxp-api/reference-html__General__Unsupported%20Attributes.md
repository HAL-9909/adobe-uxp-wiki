---
title: "Unsupported Attributes"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-html/General/Unsupported Attributes/"
summary: "The following global attributes are unsupported."
tags: ["reference-html", "General", "Unsupported Attributes"]
confidence: high
---

# reference-html › General › Unsupported Attributes
The following global attributes are unsupported.
  * `accesskey`
  * `aria*`
  * `autocapitalize`
  * `contenteditable`
  * `contextmenu`
  * `dir`
  * `dropzone`
  * `hidden`
  * `inputmode`
  * `is`
  * `item*`
  * `part`
  * `spellcheck`
  * `tabindex` (supported, but does not match the specification. Negative values are not focused, and positive values will allow focus, but tab order cannot be specified.)
  * `translate`

Along with the above items, most event handlers should be attached using `addEventListener` instead of their `on*` counterparts.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-html/General/Unsupported Attributes.md)
