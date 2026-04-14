---
title: "MessageEvent"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/HTML Events/MessageEvent/"
summary: "Creates an instance of MessageEvent. Param| Type"
tags: ["reference-js", "Global Members", "HTML Events", "MessageEvent", "HTML"]
confidence: high
---

# reference-js › Global Members › HTML Events › MessageEvent
## MessageEvent(data, origin, source, eventInit)
Creates an instance of MessageEvent.
Param| Type
---|---
data
|
`*`
origin
|
`*`
source
|
`*`
eventInit
|
`*`
## data ⇒ `string`
 **Returns** : `string` \- returns the data sent by the server.
## origin ⇒ `string`
 **Returns** : `string` \- returns the origin of the message.
## source ⇒ `string`
 **Returns** : `string` \- returns the string indicating the messageEventSource.
## type
 **Read only**
## isTrusted : `boolean`
 **Read only**
## target : `Node`
 **Read only**
## currentTarget : `Node`
 **Read only**
## bubbles : `boolean`
 **Read only**
## cancelable : `boolean`
 **Read only**
## composed : `boolean`
 **Read only**
## eventPhase
 **Read only**
## defaultPrevented : `boolean`
 **Read only**
## returnValue : `*`
## initEvent(typeArg, bubblesArg, cancelableArg)
Param| Type
---|---
typeArg
|
`string`
bubblesArg
|
`boolean`
cancelableArg
|
`boolean`
## composedPath()
Returns the event's path
 **See**
  *
  *

## preventDefault()
## stopImmediatePropagation()
## stopPropagation()
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/HTML Events/MessageEvent.md)
