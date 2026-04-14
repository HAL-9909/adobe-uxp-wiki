---
title: "PreferencesPerformance"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesperformance/"
summary: "Performance preferences. Options that could possibly affect speed of Photoshop."
tags: ["classes", "preferences", "preferencesperformance"]
confidence: high
---

# PreferencesPerformance
Performance preferences. Options that could possibly affect speed of Photoshop.
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
imageCacheLevels
|
 _number_
|
R W
|
24.0
|
Number of cached levels of image data. Used to improve screen redraw and histogram speed. Choose more Cache Levels for bigger documents with few layers; choose fewer Cache Levels for smaller documents with many layers [1,8]. _Requires Photoshop restart for changed value to take an effect._
maxRAMuse
|
 _number_
|
R W
|
24.0
|
Maximum percentage of available RAM used by Photoshop as a whole number [2,99]. _Requires Photoshop restart for changed value to take an effect._
typename
|
 _string_
|
R
|
24.0
|
The class name of the referenced object: _"PreferencesPerformance"_.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/preferences/preferencesperformance.md)
