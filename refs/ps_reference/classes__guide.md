---
title: "Guide"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/guide/"
summary: "Represents a single guide in the document."
tags: ["classes", "guide", "batchPlay"]
confidence: high
---

# Guide
Represents a single guide in the document.
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
coordinate
|
 _number_
|
R W
|
23.0
|
Position of the guide measured from the ruler origin in pixels. The value can be a decimal. Note: the user can move the ruler origin which will affect the position value of the guides. **_Fixes in Photoshop 24.0:_** \- _Return correct value when resolution is not 72 PPI_
direction
|
|
R W
|
23.0
|
Indicates whether the guide is vertical or horizontal.
docId
|
 _number_
|
R
|
23.0
|
The ID of the document of this guide.
id
|
 _number_
|
R
|
23.0
|
For use with batchPlay operations. This guide ID, along with its document ID can be used to represent this guide for the lifetime of this document or the guide.
parent
|
|
R
|
23.0
|
Owner document of this guide.
typename
|
 _string_
|
R
|
23.0
|
The class name of the referenced object: _"Guide"_.
## Methods
### delete
23.0
 _void_
Deletes the guide from the document.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 9/29/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/guide.md)
