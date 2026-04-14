---
title: "sp menu item"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-menu-item/"
summary: "Renders a menu item, with an optional checkmark indicating selection. !Links"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-menu-item", "Spectrum", "clipboard"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-menu-item
Renders a menu item, with an optional checkmark indicating selection.
![Links](https://developer.adobe.com/photoshop/uxp/2022/static/sp-menu-80ae7cfd9829f8201b3f34fd5a547d11.png)
 **See** :
  *

 **Example**

    Chicago
    New York City
    St. Louis
## Responding to events
You can respond to a click on the menu item using the `click` event.

    document.querySelector(".yourMenuItem").addEventListener("click", evt => {
        console.log("You clicked a menu item");
        evt.target.selected = !evt.target.selected;
    }):
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-menu-item.md)
