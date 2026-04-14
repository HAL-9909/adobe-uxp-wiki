---
title: "ActionSet"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/actionset/"
summary: "Handles the content in Actions panel. Actions panel will have a hierarchy of Action Sets that contain a list of Actions"
tags: ["classes", "actionset", "batchPlay", "Action", "async", "Promise"]
confidence: high
---

# ActionSet
Handles the content in Actions panel. Actions panel will have a hierarchy of Action Sets that contain a list of Actions
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
actions
|
[ _Action_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/action/)[]
|
R
|
22.1
|
List of Actions in this Action Set
id
|
 _number_
|
R
|
22.1
|
The internal ID of this Action Set Can be used for batchPlay calls, used internally
index
|
 _number_
|
R
|
22.1
|
Zero-based index of this Action Set in the Actions palette
name
|
 _string_
|
R W
|
22.1
|
The name of this Action Set, displayed in the panel
typename
|
 _string_
|
R
|
23.0
|
The class name of the referenced object: _"ActionSet"_.
## Methods
### delete
22.1
 _void_
Deletes this Action Set from the Actions panel
### duplicate
22.1
Creates a copy of this Action Set
### play
22.1
 **async** : _Promise_
Plays all Actions in this set one by one
[![Kerri Shotts](https://github.com/kerrishotts.png)![Chuck Weger](https://github.com/chuckweger.png)![Stephan Ringel](https://github.com/icaraps.png)![Barkin Aygun](https://github.com/baaygun.png)Last updated 9/29/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/actionset.md)
