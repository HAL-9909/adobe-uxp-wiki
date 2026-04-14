---
title: "Action"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/action/"
summary: "Represents an Action in the Actions palette. Actions are series of commands that can be recorded by user, and can be replayed at a later time"
tags: ["classes", "action", "batchPlay", "Action", "async", "Promise"]
confidence: high
---

# Action
Represents an Action in the Actions palette. Actions are series of commands that can be recorded by user, and can be replayed at a later time
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
id
|
 _number_
|
R
|
22.1
|
The internal ID of this Action Can be used for batchPlay calls, used internally
index
|
 _number_
|
R
|
22.1
|
Zero-based index of this Action in it's parent Action Set
name
|
 _string_
|
R W
|
22.1
|
The name of this Action, displayed in the panel Cannot be changed
parent
|
|
R
|
22.1
|
The Action Set this Action belongs to
typename
|
 _string_
|
R
|
23.0
|
The class name of the referenced object: _"Action"_.
## Methods
### delete
22.1
 _void_
Deletes this Action from the Actions panel
### duplicate
22.1
Creates a copy of this Action, placing it in the same Action Set
### play
22.1
 **async** : _Promise_
Plays this Action
[![Kerri Shotts](https://github.com/kerrishotts.png)![Chuck Weger](https://github.com/chuckweger.png)![Stephan Ringel](https://github.com/icaraps.png)![Barkin Aygun](https://github.com/baaygun.png)Last updated 9/29/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/action.md)
