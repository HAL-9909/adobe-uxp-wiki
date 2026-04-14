---
title: "active"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-css/Pseudo-classes/active/"
summary: "Matches when the selected element is active. An element is considered to be active when the user is actively clicking on the element."
tags: ["reference-css", "Pseudo-classes", "active", "CSS", "clipboard"]
confidence: high
---

# reference-css › Pseudo-classes › active
Matches when the selected element is active. An element is considered to be active when the user is actively clicking on the element.
**See:**
**Example:**

    p:active {
        background-color: yellow;
    }
## Quirks and Exceptions
  * An element that is being right-clicked is considered "active".
  * Double-clicking an element will cause it to be unable to be considered "active" until the double-click detection timer expires.

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-css/Pseudo-classes/active.md)
