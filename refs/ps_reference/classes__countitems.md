---
title: "CountItems"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/countitems/"
summary: "A collections class allowing access to the document's CountItem."
tags: ["classes", "countitems", "Document", "Color", "clipboard"]
confidence: high
---

# CountItems
A collections class allowing access to the document's CountItem.
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
length
|
 _number_
|
R
|
24.1
|
Number of [CountItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/countitem/) elements in this collection.
parent
|
|
R
|
24.1
|
The owner [Document](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/) of this CountItems collection.
typename
|
 _string_
|
R
|
24.1
|
The CountItems collection's typename.
## Methods
### activateGroupByIndex
24.1
 _void_
Activates a Count Item group by its index.
#### Parameters
Name| Type
---|---
`index`
|
 _number_
### add
24.1
Adds a new [CountItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/countitem/) to the collection.

    app.activeDocument.countItems.add({x: 20, y: 20});
#### Parameters
Name| Type
---|---
`position`
|
 _object_
`position.x`
|
 _number_
`position.y`
|
 _number_
### createGroup
24.1
 _void_
Creates a new Count Item group.
#### Parameters
Name| Type
---|---
`groupName`
|
 _string_
### getAll
24.1
[ _CountItem_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/countitem/)[]
Retrieves all [CountItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/countitem/) objects from this collection.

    app.activeDocument.countItems.getAll();
### removeAllFromActiveGroup
24.1
 _void_
Clears all [CountItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/countitem/) objects from this collection.

    app.activeDocument.countItems.removeAllFromActiveGroup();
### removeGroupByIndex
24.1
 _void_
Removes a Count Item group by its index.
#### Parameters
Name| Type
---|---
`index`
|
 _number_
### renameActiveGroup
24.1
 _void_
Renames the currently active Count Item group.
#### Parameters
Name| Type
---|---
`groupName`
|
 _string_
### setActiveColor
24.1
 _void_
Sets the Color of the Count Item marker and label.
#### Parameters
Name| Type
---|---
`color`
|
### setActiveLabelSize
24.1
 _void_
Sets the Count Item label (the number) size.
#### Parameters
Name| Type
---|---
`size`
|
 _number_
### setActiveMarkerSize
24.1
 _void_
Sets the Count Item marker (the dot) size.
#### Parameters
Name| Type
---|---
`size`
|
 _number_
### toggleActiveGroupVisibility
24.1
 _void_
Toggles the visibility of the currently selected Count Item group.
#### Parameters
Name| Type
---|---
`isVisible`
|
 _boolean_
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/countitems.md)
