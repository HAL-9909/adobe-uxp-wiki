---
title: "Clipboard"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/Data Transfers/Clipboard/"
summary: "Creates an instance of Clipboard. Note: Clipboard access is not supported for 3P plugins with manifest version upto 4. Valid manifest entry required from manifest version 5.;"
tags: ["reference-js", "Global Members", "Data Transfers", "Clipboard", "manifest", "Promise"]
confidence: high
---

# reference-js › Global Members › Data Transfers › Clipboard
## Clipboard()
Creates an instance of Clipboard.
Note: Clipboard access is not supported for 3P plugins with manifest version upto 4. Valid manifest entry required from manifest version 5.;
## setContent(data)
Set data to clipboard. Note: This is a non-standard API.
 **Returns** : `Promise`
Param| Type| Description
---|---|---
data
|
`object`
|
The data to store in the clipboard. The object keys are the mime types, so for text, use `text/plain` as a key.
 **Example**

    navigator.clipboard.setContent({"text/plain": "Hello!"});
## getContent()
Get data from clipboard. Note: This is a non-standard API.
 **Returns** : `Promise`
**Example**

    navigator.clipboard.getContent();
## write(data)
Write data to clipboard. This can be used to implement cut and copy functionality.
 **Returns** : `Promise`
**See** :
**Since** : v6.0
Param| Type| Description
---|---|---
data
|
`object`
|
The data to set.
 **Example**

    navigator.clipboard.write({"text/plain": "Hello!"});
## writeText(text)
Write text to clipboard. This can be used to implement cut and copy text functionality.
 **Returns** : `Promise`
**See** :
**Since** : v6.0
Param| Type| Description
---|---|---
text
|
`string` | `object`
|
text string to set or an object of the form {"text/plain": "text to set"}. Note that the object format will be deprecated and shouldn't be used.
 **Example**

    navigator.clipboard.writeText("Hello!");
## read()
Read data from clipboard.
 **Returns** : `Promise`
**See** :
**Since** : v6.0
**Example**

    navigator.clipboard.read();
## readText()
Read text from clipboard.
 **Returns** : `Promise`
**See** :
**Since** : v6.0
**Example**

    navigator.clipboard.readText();
## clearContent()
Clear clipboard content. Note: Nonstandard: This method is non-standard.
 **Returns** : `Promise`
**Since** : v6.0
**Example**

    navigator.clipboard.clearContent();
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/Data Transfers/Clipboard.md)
