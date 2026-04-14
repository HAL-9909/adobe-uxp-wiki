---
title: "Script"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Plugin Manager/Script/"
summary: "Script module, which contains essential properties and methods while writing scripts."
tags: ["reference-js", "Modules", "uxp", "Plugin Manager", "Script"]
confidence: high
---

# reference-js › Modules › uxp › Plugin Manager › Script
Script module, which contains essential properties and methods while writing scripts.
## args : `Array`
 **Read only** To get the arguments(if any) passed by host app, while invoking the script.
## executionContext : `ExecutionContext`
 **Read only** ExecutionContext passed by the host app, while invoking the script.
## setResult(result)
To send the execution result back to the host (if required).
Param| Type| Description
---|---|---
result
|
`HostDefinition`
|
Host defines the contract on what can be returned from scripts and its format.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Modules/uxp/Plugin Manager/Script.md)
