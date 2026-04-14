---
title: "defined"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-css/Pseudo-classes/defined/"
summary: "Represents any element that has been defined."
tags: ["reference-css", "Pseudo-classes", "defined", "CSS", "HTML", "clipboard"]
confidence: high
---

# reference-css › Pseudo-classes › defined
Represents any element that has been defined.
 **See:** [:defined](https://developer.mozilla.org/en-US/docs/Web/CSS/:defined)
 **Syntax:**

    :defined {
      /* ... */
    }
 **Example:**

Demonstrates the application of styles via `:defined`
HTML
CSS


    Standard paragraph example text

    /* Give the `p` elements distinctive background */
    p {
      background: yellow;
    }

    /* Both the custom and the built-in element are given italic text */
    :defined {
      font-style: italic;
    }

    /* Only simple-custom element is applied with green background*/
    simple-custom:defined {
      display: block;
      background: green;
    }
[![Padma Krishnamoorthy](https://github.com/padmkris123.png)Last updated 4/13/2024](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-css/Pseudo-classes/defined.md)
