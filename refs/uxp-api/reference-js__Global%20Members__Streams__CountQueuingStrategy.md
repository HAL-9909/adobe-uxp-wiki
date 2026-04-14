---
title: "CountQueuingStrategy"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/Streams/CountQueuingStrategy/"
summary: "Creates a new CountQueuingStrategy object with the provided high water mark."
tags: ["reference-js", "Global Members", "Streams", "CountQueuingStrategy"]
confidence: high
---

# reference-js › Global Members › Streams › CountQueuingStrategy
## CountQueuingStrategy(init)
Creates a new CountQueuingStrategy object with the provided high water mark.
 **Returns** : `CountQueuingStrategy`
Param| Type| Description
---|---|---
init
|
`Object`
|
Object with high water mark property.
init.highWaterMark
|
`number`
|
The total number of chunks that can be contained in the internal queue before backpressure is applied.
## highWaterMark : `number`
The high water mark.
## size()
The size of chunk, always 1.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/Streams/CountQueuingStrategy.md)
