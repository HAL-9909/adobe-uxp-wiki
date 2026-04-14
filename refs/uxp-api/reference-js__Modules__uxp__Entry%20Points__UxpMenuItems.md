---
title: "UxpMenuItems"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Entry Points/UxpMenuItems/"
summary: "Class describing the menu of a panel."
tags: ["reference-js", "Modules", "uxp", "Entry Points", "UxpMenuItems"]
confidence: high
---

# reference-js › Modules › uxp › Entry Points › UxpMenuItems
## UxpMenuItems()
Class describing the menu of a panel.
## size : `Number`
 **Read only** Get number of menu items
## getItem(id)
Get menu item with specified id
 **Returns** : `UxpMenuItem`
Param| Type
---|---
id
|
`string`
## getItemAt(index)
Get menu item at specified index
 **Returns** : `UxpMenuItem`
Param| Type
---|---
index
|
`Number`
## insertAt(index, newItem)
Inserts/replaces the menu item at the specified index with the new menu item. index  size of menuItems array : throws invalid index exception
Param| Type| Description
---|---|---
index
|
`Number`
|
newItem
|
`Object`
|
see 'entrypoints.setup' api for menu item description.
## removeAt(index)
Removes menu item from specified index.
Param| Type
---|---
index
|
`Number`
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Modules/uxp/Entry Points/UxpMenuItems.md)
