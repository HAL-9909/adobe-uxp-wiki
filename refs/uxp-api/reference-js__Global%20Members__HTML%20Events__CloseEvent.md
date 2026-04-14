---
title: "CloseEvent"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/HTML Events/CloseEvent/"
summary: "Creates an instance of CloseEvent. Param| Type"
tags: ["reference-js", "Global Members", "HTML Events", "CloseEvent", "HTML"]
confidence: high
---

# reference-js › Global Members › HTML Events › CloseEvent
## CloseEvent(code, reason, wasClean)
Creates an instance of CloseEvent.
Param| Type
---|---
code
|
`*`
reason
|
`*`
wasClean
|
`*`
## code ⇒ `number`
 **Returns** : `number` \- returns the close code sent by the server.
## reason ⇒ `number`
 **Returns** : `number` \- returns the string indicating the reason the server closed the connection..
## wasClean ⇒ `boolean`
 **Returns** : `boolean` \- returns a boolean that inndicates whether or not the connection was cleanly closed.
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
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/HTML Events/CloseEvent.md)
