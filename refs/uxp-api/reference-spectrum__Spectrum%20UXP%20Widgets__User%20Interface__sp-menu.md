---
title: "sp menu"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-menu/"
summary: "Renders a menu with menu items. Inside the sp-menu, a series of sp-menu-item or sp-menu-divider elements may exist. !Menus"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-menu", "Spectrum", "clipboard"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-menu
Renders a menu with menu items. Inside the `sp-menu`, a series of `sp-menu-item` or `sp-menu-divider` elements may exist.
![Menus](https://developer.adobe.com/photoshop/uxp/2022/static/sp-menu-80ae7cfd9829f8201b3f34fd5a547d11.png)
 **See** :
  *

 **Example**


         Deselect
         Select inverse
         Feather...
         Select and mask...

         Save selection
         Make work path

## Responding to events
You can respond to changes in the menu using the `change` event.

    document.querySelector(".yourMenu").addEventListener("change", evt => {
        console.log(`Selected item: ${evt.target.selectedIndex}`);
    })
## Quirks
  * `sp-menu-divider` elements will only render inside an `sp-dropdown`.

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-menu.md)
