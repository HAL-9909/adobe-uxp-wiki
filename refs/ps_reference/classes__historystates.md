---
title: "HistoryStates"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/historystates/"
summary: "A collections class allowing for array access into a document's history states, while also providing familiar methods from ExtendScript, like getByName"
tags: ["classes", "historystates", "Document", "History", "clipboard"]
confidence: high
---

# HistoryStates
A collections class allowing for array access into a document's history states, while also providing familiar methods from ExtendScript, like `getByName`

    // Iterate through all history states
    app.activeDocument.historyStates.forEach(h => console.log(h.name));

    // Find all snapshot history states
    var snapshots = app.activeDocument.historyStates.filter(h => h.snapshot)
## Indexable
▪ [index: _number_ ]: [_HistoryState_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/historystate/)
Used to access the history states in the collection.

    // Iterate through all history states
    app.activeDocument.historyStates.forEach(h => console.log(h.name));

    // Find all snapshot history states
    var snapshots = app.activeDocument.historyStates.filter(h => h.snapshot)
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
length
|
 _number_
|
R
|
22.5
|
Number of [HistoryState](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/historystate/) elements in this collection.
parent
|
Document
|
R
|
22.5
|
The owner document of this HistoryState collection.
## Methods
### getByName
22.5
Find the first history state with the matching name.
#### Parameters
Name| Type
---|---
`name`
|
 _string_
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/historystates.md)
