---
title: "sp action button"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-action-button/"
summary: "Renders an action button. !Action Buttons"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-action-button", "Spectrum", "Color"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-action-button
Renders an action button.
![Action Buttons](https://developer.adobe.com/photoshop/uxp/2022/static/sp-action-button-c6e6ffbe102baae6a70116f46d4cf86a.png)
 **See** :
  *
  *

 **Example**

    An Action
## Variants
There are several variations that are supported.
### Disabled

    Disabled
### Quiet

    A quiet button
### With icon
#### Built-in SVG icon


        Zoom

#### Custom SVG icon


        Edit Text

### Icon only
#### Built-in SVG icon


#### Custom SVG icon


## Responding to events
You can respond to a click on the action button using the `click` event.

    document.querySelector(".yourActionButton").addEventListener("click", evt => {
        console.log("Action Button clicked");
    })
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-action-button.md)
