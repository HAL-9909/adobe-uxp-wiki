---
title: "ExecutionContext"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/executioncontext/"
summary: "This object is passed to the callback of core.executeAsModal for modality related APIs. Name| Type| Min Version| Description"
tags: ["objects", "options", "executioncontext", "executeAsModal", "History", "Promise"]
confidence: high
---

# ExecutionContext
This object is passed to the callback of `core.executeAsModal` for modality related APIs.
Name| Type| Min Version| Description
---|---|---|---
hostControl
|
 _object_
|
23.0
|
Use the methods in here to control Photoshop state.
hostControl.resumeHistory
|
(`params`: [_ResumeHistorySuspensionOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/resumehistorysuspensionoptions/), `commit?`: _boolean_ ) => _Promise_
|
23.0
|
Call to resume history on a target document. commit (optional): if false, the current modified document state is dropped, and the document returns to the state when `suspendHistory` was invoked.
hostControl.suspendHistory
|
(`params`: [_HistoryStateInfo_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/historystateinfo/)) => _Promise_
|
23.0
|
Call to suspend history on a target document, returns the suspension ID which can be used for resumeHistory.
isCancelled
|
 _boolean_
|
23.0
|
True if user has cancelled the modal interaction.
onCancel
|
 _void_
|
23.0
|
If assigned a method, it will be called when user cancels the modal interaction.
reportProgress
|
 _void_
|
23.0
|
Call this to customize the progress bar.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/objects/options/executioncontext.md)
