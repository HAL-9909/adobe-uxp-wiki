---
title: "sp textarea"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-textarea/"
summary: "Renders a text area with optional associated label. !Text areas"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-textarea", "Spectrum", "clipboard"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-textarea
Renders a text area with optional associated label.
![Text areas](https://developer.adobe.com/photoshop/uxp/2022/static/sp-textarea-66be2a64168ad653ede7498d9ffebad9.png)
 **See** :
  *
  *

 **Example**


        Name

## Variants and states
There are several different variants for text areas.
### Disabled
Indicates that the text area is disabled.


### Valid
Indicates that the value of the text area is valid.


### Invalid
Indicates that the value of the text area is invalid.


### Quiet
Styles the text area in a quieter, simpler appearance.


## Responding to events
You can respond to changes on the text area using the `change` and `input` events.

    document.querySelector(".yourTextArea").addEventListener("input", evt => {
        console.log(`New value: ${evt.target.value}`);
    })
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-textarea.md)
