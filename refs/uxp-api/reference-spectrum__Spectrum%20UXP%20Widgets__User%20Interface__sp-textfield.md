---
title: "sp textfield"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-textfield/"
summary: "Renders a text field with optional associated label. !Text areas"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-textfield", "Spectrum", "clipboard"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-textfield
Renders a text field with optional associated label.
![Text areas](https://developer.adobe.com/photoshop/uxp/2022/static/sp-textfield-93334a4a477db7b740f81ecd2854f35a.png)
 **See** :
  *
  *

 **Example**


        Phone Number

## Variants and states
There are several different variants for text fields.
### Disabled
Indicates that the text field is disabled.


### Valid
Indicates that the value of the text field is valid.


### Invalid
Indicates that the value of the text field is invalid.


### Quiet
Styles the text field in a quieter, simpler appearance.


### Numeric fields
Restricts the text field to numeric data. You cannot currently specify minimum, maximum, or steps. The numeric value must be between -214,748.36 and 214,748.36, or an error will be displayed and the value capped to the nearest acceptable value.


### Search fields
Adds a search icon to indicate that the text will be used for searching.


### Password fields
Styles the entered text in a way that it is not visible what is being typed.


The password field's `value` cannot be read on macOS. This is a bug and will be fixed in the future. You can work around this by switching the `type` to `text` on `focus`, and then switching the `type` back to `password` on `blur`.
## Responding to events
You can respond to changes on the text area using the `change` and `input` events.

    document.querySelector(".yourTextField").addEventListener("input", evt => {
        console.log(`New value: ${evt.target.value}`);
    })
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-textfield.md)
