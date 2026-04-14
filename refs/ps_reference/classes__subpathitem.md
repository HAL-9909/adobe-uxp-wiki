---
title: "SubPathItem"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/"
summary: "Represents a subpath; a collection of subpaths make up a PathItem."
tags: ["classes", "subpathitem"]
confidence: high
---

# SubPathItem
Represents a subpath; a collection of subpaths make up a [PathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/).
Create these objects by passing [SubPathInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathinfo/) objects to [PathItems.add](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitems/#add)() method. This method creates a `SubPathItem` object for each [SubPathInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathinfo/) object, and creates and then returns a new [PathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/) object for the path represented by all of the subpaths. Access these objects in the [PathItem.subPathItems](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/#subpathitems) collection.
  * Use the [SubPathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/) object to retrieve information about existing subpaths. The properties are read-only.
  * Use [SubPathInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathinfo/) to create subpaths; the properties are read-write.

 _Added in Photoshop 23.3_
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
closed
|
 _boolean_
|
R
|
23.3
|
True if the path is closed.
operation
|
|
R
|
23.3
|
How this `SubPathItem` behaves when it intersects another. Specifies how to combine the shapes if the destination path already has a selection.
parent
|
|
R
|
23.3
|
The path that contains this subpath.
pathPoints
|
|
R
|
23.3
|
The collection of the [PathPoint](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathpoint/)s on this `SubPathItem`.
typename
|
 _string_
|
R
|
23.3
|
The class name of the referenced object: _"SubPathItem"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/subpathitem.md)
