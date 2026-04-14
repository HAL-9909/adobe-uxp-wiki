---
title: "sp radio group"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-radio-group/"
summary: "Renders a group of radio buttons horizontally or vertically (column layout), with an optional field label. !Radio groups"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-radio-group", "Spectrum", "clipboard"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-radio-group
Renders a group of radio buttons horizontally or vertically (column layout), with an optional field label.
![Radio groups](https://developer.adobe.com/photoshop/uxp/2022/static/sp-radio-6f4b5ee602f44894944fbcb81ecff3e0.png)
 **See** :
  *
  *

 **Example**


        Select a product:
        Adobe Photoshop
        Adobe XD

## Layout
By default, radio groups are laid out horizontally. If you add the `column` attribute, the radio group will be laid out vertically.


        Adobe Photoshop
        Adobe XD

## Responding to events
You can respond to changes in the radio group using the `change` event.

    document.querySelector(".yourRadioGroup").addEventListener("change", evt => {
        console.log(`Selected item: ${evt.target.value}`);
    })
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-radio-group.md)
