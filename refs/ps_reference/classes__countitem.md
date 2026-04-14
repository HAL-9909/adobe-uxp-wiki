---
title: "CountItem"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/countitem/"
summary: "• Readonly groupIndex : _number_ The index of the Group the CountItem belongs to."
tags: ["classes", "countitem"]
confidence: high
---

# CountItem
## Properties
### groupIndex
• `Readonly` **groupIndex** : _number_
The index of the Group the CountItem belongs to.
### itemIndex
• `Readonly` **itemIndex** : _number_
The itemIndex of the CountItem as received from the descriptor.
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
parent
|
|
R
|
24.1
|
The document collection in which we will find this and all other CountItems collected.
position
|
 _object_
|
R
|
24.1
|
The position of the CountItem as an object with x and y properties in pixels.
typename
|
 _string_
|
R
|
24.1
|
The class name of the referenced CountItem object
## Methods
### move
24.1
 _void_
Moves the CountItem to a new position.
#### Parameters
Name| Type| Description
---|---|---
`position`
|
 _object_
|
: Object with x and y properties in pixels;
`position.x`
|
 _number_
|
-
`position.y`
|
 _number_
|
-
### remove
24.1
 _void_
Removes the CountItem from the document.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/countitem.md)
