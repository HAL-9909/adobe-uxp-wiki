---
title: "WarpStyle"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/warpstyle/"
summary: "The Class that stores properties related to the Warp Text dialog."
tags: ["classes", "warpstyle", "async", "Promise"]
confidence: high
---

# WarpStyle
The Class that stores properties related to the Warp Text dialog.
## Properties
Name| Type| Access| Default| Range| Min Version| Description
---|---|---|---|---|---|---
bend
|
 _number_
|
R W
|
-
|
-100..100
|
24.1
|
The warp bend as a percentage.
direction
|
|
R W
|
HORIZONTAL
|
-
|
24.1
|
The warp direction
horizontalDistortion
|
 _number_
|
R W
|
-
|
-100..100
|
24.1
|
The horizontal distortion of the warp as a percentage.
style
|
|
R W
|
NONE
|
-
|
24.1
|
he style of warp to apply to the text.
verticalDistortion
|
 _number_
|
R W
|
-
|
-100..100
|
24.1
|
The vertical distortion of the warp as a percentage.
## Methods
### reset
24.1
 **async** : _Promise_
Reset the WarpStyle to its default values.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/warpstyle.md)
