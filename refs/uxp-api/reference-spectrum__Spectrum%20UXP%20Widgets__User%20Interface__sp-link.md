---
title: "sp link"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-link/"
summary: "Renders a link, that when clicked can launch a webpage in the user's default browser. !Links"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-link", "Spectrum", "clipboard"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-link
Renders a link, that when clicked can launch a webpage in the user's default browser.
![Links](https://developer.adobe.com/photoshop/uxp/2022/static/sp-link-1071bef479e3a61392d336f27eab7682.png)
 **See** :
  *
  *

 **Example**

    Adobe
## Variations
### Over Background

    This link has more contrast, suitable for rendering over a colored background.
### Quiet

    This is a quiet link
## Responding to events
You can respond to a click on the link using the `click` event. However, you cannot prevent the navigation to the URL specified by `href`. If the `href` attribute is not specified, no browser will be launched.

    document.querySelector(".yourLink").addEventListener("click", evt => {
        console.log("You clicked a link");
    })
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-link.md)
