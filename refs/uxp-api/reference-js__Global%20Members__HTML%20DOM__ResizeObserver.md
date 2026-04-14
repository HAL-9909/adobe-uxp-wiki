---
title: "ResizeObserver"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/HTML DOM/ResizeObserver/"
summary: "Provides a mechanism to observe changes to the size of an element's content or border box. Param| Type| Description"
tags: ["reference-js", "Global Members", "HTML DOM", "ResizeObserver", "HTML"]
confidence: high
---

# reference-js › Global Members › HTML DOM › ResizeObserver
## ResizeObserver(callback)
Provides a mechanism to observe changes to the size of an element's content or border box.
Param| Type| Description
---|---|---
callback
|
`ResizeObserverCallback`
|
The function called whenever a resize event is triggered.
## observe(target, [options])
Starts observing the specified target element for size changes.
 **See** : [ResizeObserver - observe](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/observe)
**Since** : v8.1
Param| Type| Default| Description
---|---|---|---
target
|
`Element`
|
|
The element to be observed.
[options]
|
`Object`
|
`{}`
|
Options to configure the observation. Default is `{ box: "content-box" }`.
[options.box]
|
`string`
|
|
Specifies which box model to observe. Can be "content-box" or "border-box".
## unobserve(target)
Stops observing the specified target element.
 **See** : [ResizeObserver - unobserve](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/unobserve)
**Since** : v8.1
Param| Type| Description
---|---|---
target
|
`Element`
|
The element to stop observing.
## disconnect()
Disconnects the ResizeObserver instance from all observed target elements.
 **See** : [ResizeObserver - disconnect](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/disconnect)
**Since** : v8.1
[![Padma Krishnamoorthy](https://github.com/padmkris123.png)Last updated 11/28/2024](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/HTML DOM/ResizeObserver.md)
