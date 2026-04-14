---
title: "Channel"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/channel/"
summary: "Represents a channel in a Photoshop document. You can access instances of channels using one of these methods:"
tags: ["classes", "channel", "Document", "Channel", "Color", "async"]
confidence: high
---

# Channel
Represents a channel in a Photoshop document. You can access instances of channels using one of these methods:

    // An array of component channels in the document
    const componentChannels = app.activeDocument.componentChannels

    // An array of active (selected) channels in the document
    const activeChannels = app.activeDocument.activeChannels

    // Reference a document's Red channel
    const redChannel = app.activeDocument.channels[0]
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
color
|
|
R W
|
23.0
|
The color of the channel.
histogram
|
 _number_ []
|
R
|
23.0
|
A histogram containing the number of pixels at each color intensity level for this channel. The array contains 256 members. The target channel must be visible.
kind
|
|
R W
|
23.0
|
The type or kind of the channel.
name
|
 _string_
|
R W
|
23.0
|
The name of the channel. For component channels this name can be localized. **_Fixes in Photoshop 24.6_** \- _For component channel it is no longer converted into lowercase and is same as in UI_ \- _For component channel it will throw an error if channel no longer exist in document_
opacity
|
 _number_
|
R W
|
23.0
|
The opacity or solidity of the channel.
parent
|
|
R
|
23.0
|
The containing document.
visible
|
 _boolean_
|
R W
|
23.0
|
The visibility of the channel.
## Methods
### duplicate
23.0
 **async** : _Promise_
Duplicates the channel to the parent document, or a target document if specified.

    // duplicate the channel
    await channel.duplicate()

    // duplicate to a different, compatible document
    const newDoc = psApp.documents[1]
    await channel.duplicate(newDoc)
#### Parameters
Name| Type| Description
---|---|---
`targetDocument?`
|
|
if specified, duplicate to a different document target.
### merge
23.0
 _Promise_
Merges a Spot Color channel into the component channels.
### remove
23.0
 _Promise_
Deletes the channel.
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 9/29/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/channel.md)
