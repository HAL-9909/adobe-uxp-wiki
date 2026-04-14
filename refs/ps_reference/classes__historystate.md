---
title: "HistoryState"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/historystate/"
summary: "Represents a single history state in the History panel."
tags: ["classes", "historystate", "batchPlay", "History"]
confidence: high
---

# HistoryState
Represents a single history state in the History panel.
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
docId
|
 _number_
|
R
|
22.5
|
The ID of the document of this history state.
id
|
 _number_
|
R
|
22.5
|
For use with batchPlay operations. This history ID, along with its document ID can be used to represent this history state for the lifetime of this document.
name
|
 _string_
|
R
|
22.5
|
The name of this history state as it appears on history panel.
parent
|
|
R
|
22.5
|
Owner document of this history state.
snapshot
|
 _boolean_
|
R
|
22.5
|
Whether this history state is a snapshot or an automatically generated history state.
typename
|
 _string_
|
R
|
23.0
|
The class name of the referenced object: _"HistoryState"_.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 9/29/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/historystate.md)
