---
title: "SubPathInfo"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathinfo/"
summary: "An array of PathPointInfo objects that describes a straight or curved segment of a path, used to create a SubPathItem."
tags: ["classes", "subpathinfo"]
confidence: high
---

# SubPathInfo
An array of [PathPointInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathpointinfo/) objects that describes a straight or curved segment of a path, used to create a [SubPathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/).
Pass an array of these objects to the [PathItems.add](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitems/#add)() method. This method creates a [SubPathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/) object for each `SubPathInfo` object, and creates and returns a new [PathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/) object for the path represented by all of the subpaths.
  * Use `SubPathInfo` to create subpaths; the properties are read-write.
  * Use the [SubPathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/) object to retrieve information about existing subpaths. The properties are read-only.

## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
closed
|
 _boolean_
|
R W
|
23.3
|
True if the path describes an enclosed area.
entireSubPath
|
[ _PathPointInfo_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathpointinfo/)[]
|
R W
|
23.3
|
An array composed of the sub-path's [PathPoint](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathpoint/) objects.
operation
|
|
R W
|
23.3
|
The subpath's operation on other subpaths. Specifies how to combine the shapes if the destination path already has a selection.
typename
|
 _string_
|
R
|
23.3
|
The class name of the referenced object: _"SubPathInfo"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/subpathinfo.md)
