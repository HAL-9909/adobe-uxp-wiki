---
title: "sp checkbox"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-checkbox/"
summary: "Renders a checkbox with associated label. !Checkboxes"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-checkbox", "Spectrum", "clipboard"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-checkbox
Renders a checkbox with associated label.
![Checkboxes](https://developer.adobe.com/photoshop/uxp/2022/static/sp-checkbox-5bd51adbd84339861a1a0839c4f31756.png)
 **See** :
  *
  *

 **Example**

    Include all metadata
## States
There are several states that are supported.
### Checked

    Checked
### Indeterminate

    Indeterminate
### Disabled

    Disabled
### Invalid

    Invalid
## Responding to events
You can respond to changes in the checkbox using the `change` or `input` events.

    document.querySelector(".yourCheckbox").addEventListener("change", evt => {
        console.log(`Is the checkbox checked: ${evt.target.checked}`);
    })
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-checkbox.md)
