---
title: "PreferencesHistory"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferenceshistory/"
summary: "All preferences related to history logging"
tags: ["classes", "preferences", "preferenceshistory", "History"]
confidence: high
---

# PreferencesHistory
All preferences related to history logging
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
createFirstSnapshot
|
 _boolean_
|
R W
|
24.0
|
If true, automatically makes the first snapshot when a new document is created
editLogItems
|
|
R W
|
24.0
|
Options for edit log items. Sets `history.useHistoryLog = true` as side effect.
nonLinearHistory
|
 _boolean_
|
R W
|
24.0
|
If true, allows non-linear history
numberOfHistoryStates
|
 _number_
|
R W
|
24.0
|
The whole number of history states to preserve [1,1000].
saveLogItems
|
|
R W
|
24.0
|
Options for saving the history items. It can be metadata, file or both. Sets `history.useHistoryLog = true` as side effect.
typename
|
 _string_
|
R
|
24.0
|
The class name of the referenced object: _"PreferencesHistory"_.
useHistoryLog
|
 _boolean_
|
R W
|
24.0
|
Turn on and off the history logging
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/preferences/preferenceshistory.md)
