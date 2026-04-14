---
title: "sp button"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-button/"
summary: "<sp-button>Vectorize</sp-button>"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-button", "Spectrum", "Color"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-button
![Buttons](https://developer.adobe.com/photoshop/uxp/2022/static/sp-button-b65e7b15723b362f719ec361a604f030.png)
 **See** :
  *
  *

 **Example**

    Vectorize
## Variants
There are several variations that are supported.
### Call to action
Renders a "call to action"-style button. This is the default variant if no variant is provided.

    Click me
### Primary
Renders a "primary" button.

    Click me
### Secondary
Renders a "secondary" button.

    Click me
### Warning
Renders a button intended to be used to indicate negative consequences to the action, such as an action that can't be undone.
Spectrum Web Components now uses a `negative` variant. This will be addressed in a future update.

    Click me
### Over Background
Renders a button that's suitable over a background (such as an image).

    Over an Image
### Disabled

    Disabled
### Quiet
Quiet buttons do not have a border, and are less visually distracting.
Quiet buttons do not support the `cta` variant.

    A quiet button
### With icon
#### Built-in SVG icon


        Zoom

#### Custom SVG icon


        Edit Text

## Responding to events
You can respond to a click on the button using the `click` event.

    document.querySelector(".yourButton").addEventListener("click", evt => {
        console.log("Button clicked");
    })
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-button.md)
