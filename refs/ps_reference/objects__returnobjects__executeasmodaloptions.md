---
title: "ExecuteAsModalOptions"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/returnobjects/executeasmodaloptions/"
summary: "Name| Type| Min Version| Description"
tags: ["objects", "returnobjects", "executeasmodaloptions", "executeAsModal"]
confidence: high
---

# ExecuteAsModalOptions
Name| Type| Min Version| Description
---|---|---|---
commandName
|
 _string_
|
22.5
|
Name of the command. It will be shown in the progress bar if the operation takes a noticeable amount of time.
descriptor
|
 _object_
|
22.5
|
An object literal that is passed as the second parameter of `targetFunction` following an [executeAsModal](https://developer.adobe.com/../executeasmodal) call. Cannot include functions.
interactive
|
 _boolean_
|
23.3
|
Optional mode where UI interactions are permissible within the executeAsModal state. Useful for allowing users to input data into invoked dialogs or workspaces. See [Modal Execution](https://developer.adobe.com/../executeasmodal).
timeOut
|
 _number_
|
25.10
|
If an existing modal state is encountered at execution, this request will retry until this duration of seconds has passed.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/returnobjects/executeasmodaloptions.md)
