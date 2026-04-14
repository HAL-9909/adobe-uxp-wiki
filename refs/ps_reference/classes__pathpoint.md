---
title: "PathPoint"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathpoint/"
summary: "Represents the anchor and control-handle endpoints for a path segment."
tags: ["classes", "pathpoint"]
confidence: high
---

# PathPoint
Represents the anchor and control-handle endpoints for a path segment. Each point (the anchor point, left-direction point, and right-direction point) is an array containing X and Y position coordinates.
  * Use the `PathPoint` object to retrieve information about the points that describe existing path segments. The properties are read-only. Access [PathPoint](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathpoint/) objects through the [SubPathItem.pathPoints](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/#pathpoints) property.
  * Use [PathPointInfo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathpointinfo/) with [PathItems.add](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitems/#add)() to create path points. The properties are writeable.

For paths that are straight segments (not curved), the coordinates of all three points are the same. For curved segments, the coordinates are different. The difference between the anchor point and the left or right direction points determines the arc of the curve. Use the left direction point to bend the curve "outward" or make it convex; or use the right direction point to bend the curve "inward" or make it concave.
 _Added in Photoshop 23.3_
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
anchor
|
 _number_ []
|
R
|
23.3
|
The coordinates of the anchor point of the curve, in `[horizontal, vertical]` format.
kind
|
|
R
|
23.3
|
The role (corner or smooth) this point plays in the containing path segment.
leftDirection
|
 _number_ []
|
R
|
23.3
|
The location of the left-direction endpoint ('in' position), in `[horizontal, vertical]` format.
parent
|
|
R
|
23.3
|
The containing SubPath object.
rightDirection
|
 _number_ []
|
R
|
23.3
|
The location of the right-direction endpoint ('out' position), in `[horizontal, vertical]` format.
typename
|
 _string_
|
R
|
23.3
|
The class name of the referenced object: _"PathPoint"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/pathpoint.md)
