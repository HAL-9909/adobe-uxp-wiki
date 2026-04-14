---
title: "sp dropdown"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-dropdown/"
summary: "Renders a dropdown with menu items. The dropdown must contain a sp-menu with slot=\\\"options\\\", and inside the sp-menu, a series of sp-menu-item or sp-menu-divider elements. !Dropdowns"
tags: ["reference-spectrum", "Spectrum UXP Widgets", "User Interface", "sp-dropdown", "Spectrum", "clipboard"]
confidence: high
---

# reference-spectrum › Spectrum UXP Widgets › User Interface › sp-dropdown
Renders a dropdown with menu items. The dropdown must contain a [sp-menu](https://developer.adobe.com/uxp-api/reference-spectrum/User%20Interface/sp-menu/) with `slot="options"`, and inside the `sp-menu`, a series of `sp-menu-item` or `sp-menu-divider` elements.
![Dropdowns](https://developer.adobe.com/photoshop/uxp/2022/static/sp-dropdown-977b28bb95db3ceff0b96561ed9cf2ee.png)
 **See** :
  *
  *

 **Example**


             Deselect
             Select inverse
             Feather...
             Select and mask...

             Save selection
             Make work path


## Variations
Dropdowns come in several different variations.
### Quiet

    ...
### Disabled

    ...
### Invalid

    ...
## Responding to events
You can respond to changes in the dropdown using the `change` event.

    document.querySelector(".yourDropdown").addEventListener("change", evt => {
        console.log(`Selected item: ${evt.target.selectedIndex}`);
    })
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/Spectrum UXP Widgets/User Interface/sp-dropdown.md)
