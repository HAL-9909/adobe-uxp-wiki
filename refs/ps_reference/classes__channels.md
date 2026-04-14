---
title: "Channels"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/channels/"
summary: "A collections class allowing for array access into a document's channels, while also providing familiar methods from ExtendScript, like getByName"
tags: ["classes", "channels", "Document", "Channel", "Color", "clipboard"]
confidence: high
---

# Channels
A collections class allowing for array access into a document's channels, while also providing familiar methods from ExtendScript, like `getByName`

    // Iterate through all channels in the document
    app.activeDocument.channels.forEach(h => console.log(h.name));
 ** _Fixes in Photoshop 24.6_**
  *  _Component channels should work now correctly in non-English localizations_
  *  _Channel should be now returned correctly in Bitmap and Indexed Color modes_

## Indexable
▪ [index: _number_ ]: [_Channel_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/channel/)
Used to access the channels in the collection

    // Iterate through all channels in the document
    app.activeDocument.channels.forEach(h => console.log(h.name));
 ** _Fixes in Photoshop 24.6_**
  *  _Component channels should work now correctly in non-English localizations_
  *  _Channel should be now returned correctly in Bitmap and Indexed Color modes_

## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
length
|
 _number_
|
R
|
23.0
|
Number of Channel elements in this collection.
parent
|
|
R
|
23.0
|
The owner document of this Channel collection.
typename
|
 _string_
|
R
|
23.0
|
The name for this object collection: Channels.
## Methods
### add
23.0
Create a new alpha channel in this document.
### getByName
23.0
Find the first channel with the matching name.
 ** _Fixes in Photoshop 24.6_**
  * *Non-English locales return correctly for component channels.

#### Parameters
Name| Type
---|---
`name`
|
 _string_
### removeAll
23.0
 _void_
Remove all Alpha channels in the parent document.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/channels.md)
