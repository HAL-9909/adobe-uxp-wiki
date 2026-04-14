---
title: "sp radio"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-radio/"
summary: "Renders a radio button with associated label. !Radio groups"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-radio", "Spectrum", "clipboard"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-radio
Renders a radio button with associated label.
![Radio groups](https://developer.adobe.com/photoshop/uxp/2022/static/sp-radio-6f4b5ee602f44894944fbcb81ecff3e0.png)
 **See** :
  *
  *

 **Example**

    Adobe Photoshop
## Variants and states
There are several different variants and states for radio buttons.
### Checked
Indicates that the radio button is selected.

    Adobe Photoshop
### Disabled
Indicates that the radio button is disabled.

    Adobe Photoshop
### Invalid
Indicates that the radio button selection is invalid.

    Adobe Photoshop
### Emphasized
Indicates that the radio button selection is emphasized.

    Adobe Photoshop
## Responding to events
You can respond to clicks on the radio button using the `click` event.

    document.querySelector(".yourRadioButton").addEventListener("click", evt => {
        console.log(`You clicked: ${evt.target.value}`);
    })
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-radio.md)
