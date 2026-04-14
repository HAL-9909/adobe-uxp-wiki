---
title: "PathItems"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitems/"
summary: "The collection of PathItem objects in a document. Access through the Document.pathItems collection property."
tags: ["classes", "pathitems", "Document"]
confidence: high
---

# PathItems
The collection of [PathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/) objects in a document.
Access through the [Document.pathItems](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#pathitems) collection property. To create new paths, see [PathPointInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathpointinfo/) and [SubPathInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathinfo/) classes and pass them to [PathItems.add](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitems/#add)() method.
## Indexable
▪ [index: _number_ ]: [_PathItem_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/)
Used to access the paths in the collection.
Access through the [Document.pathItems](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#pathitems) collection property. To create new paths, see [PathPointInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathpointinfo/) and [SubPathInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathinfo/) classes and pass them to [PathItems.add](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitems/#add)() method.
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
length
|
 _number_
|
R
|
23.3
|
Number of [PathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/) objects in this collection.
parent
|
Document
|
R
|
23.3
|
The owner document of this PathItem collection.
## Methods
### add
23.3
Creates a new path item object and adds it to this collection.
A new [SubPathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/) object is created for each [SubPathInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathinfo/) object provided in `entirePath`, and those [SubPathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/) objects are added to the [PathItem.subPathItems](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/#subpathitems) collection of the returned [PathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/).
#### Parameters
Name| Type
---|---
`name`
|
 _string_
`entirePath`
|
[ _SubPathInfo_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathinfo/)[]
### getByName
23.3
Retrieve the first PathItem matching the given name.
#### Parameters
Name| Type| Description
---|---|---
`name`
|
 _string_
|
Name to find
### removeAll
23.3
 _void_
Removes all paths from this collection.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/pathitems.md)
