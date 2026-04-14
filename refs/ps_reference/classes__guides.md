---
title: "Guides"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/guides/"
summary: "A collections class allowing for array access into a document's guides Access this collection through Document.guides property. For example, following adds a new guide to the collection:"
tags: ["classes", "guides", "Document", "clipboard"]
confidence: high
---

# Guides
A collections class allowing for array access into a document's guides
Access this collection through [Document.guides](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#guides) property. For example, following adds a new guide to the collection:

    app.activeDocument.guides.add(Constants.Direction.HORIZONTAL, 20);
## Indexable
▪ [index: _number_ ]: [_Guide_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/guide/)
Used to access the guides in the collection.
Access this collection through [Document.guides](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#guides) property. For example, following adds a new guide to the collection:

    app.activeDocument.guides.add(Constants.Direction.HORIZONTAL, 20);
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
length
|
 _number_
|
R
|
23.0
|
Number of [Guide](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/guide/) elements in this collection.
parent
|
|
R
|
23.0
|
The owner document of this Guide collection.
## Methods
### add
23.0
Adds a guide for the collection at the given coordinate and direction
 ** _Fixes in Photoshop 24.0:_**
  *  _Correct coordinate when resolution is not 72 PPI_
  *  _Returns valid instance of guide_

#### Parameters
Name| Type| Description
---|---|---
`direction`
|
|
Indicates whether the guide is vertical or horizontal
`coordinate`
|
 _number_
|
Position of the guide measured from the ruler origin in pixels. The value can be a decimal. Note: the user can move the ruler origin which will affect the position value of the guides.
### removeAll
23.0
 _void_
Clears all guides from this collection.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/guides.md)
