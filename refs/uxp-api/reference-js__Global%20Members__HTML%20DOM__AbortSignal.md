---
title: "AbortSignal"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/HTML DOM/AbortSignal/"
summary: "Please note that AbortSignal works only for web streams."
tags: ["reference-js", "Global Members", "HTML DOM", "AbortSignal", "HTML"]
confidence: high
---

# reference-js › Global Members › HTML DOM › AbortSignal
Please note that AbortSignal works only for web streams.
## aborted : `boolean`
Whether the request that the signal is communicating with is aborted or not
## reason : `*`
The abort reason, once the signal has aborted. `Undefined` when the signal has not been aborted.
## throwIfAborted()
Throws the signal's abort reason if the signal has been aborted. Otherwise, it does nothing.
## abort(reason)
Creates an AbortSignal object that is already set as aborted.
 **Returns** : `AbortSignal` \- AbortSignal object with the AbortSignal.aborted property is set to true and AbortSignal.reason set to the specified or default reason
Param| Type
---|---
reason
|
`*`
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/HTML DOM/AbortSignal.md)
