---
title: "DOMTokenList"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/HTML DOM/DOMTokenList/"
summary: "DOMTokenList supports the ClassList and other token list functionality"
tags: ["reference-js", "Global Members", "HTML DOM", "DOMTokenList", "HTML"]
confidence: high
---

# reference-js › Global Members › HTML DOM › DOMTokenList
DOMTokenList supports the ClassList and other token list functionality
 **See**
  *
  *

## length
 **Read only** Returns the number of tokens in the list
 **See** :
## value
 **Read only** The serialized string value of the token list
 **See** :
## add(...tokens)
Adds the specified tokens to the token list. If the token is already present, no error is thrown.
 **Throws** :
  * `DOMException`

**See** :
Param| Type
---|---
...tokens
|
`string`
## remove(...tokens)
Removes the specified items from the token list. If the token is not present, no error is thrown.
 **Throws** :
  * `DOMException`

**See** :
Param| Type
---|---
...tokens
|
`string`
## replace(oldToken, newToken)
Replaces an old token with a new token. If the old token doesn't exist, no action occurs, and `false` is returned.
 **Throws** :
  * `DOMException`

**See** :
Param| Type
---|---
oldToken
|
`any`
newToken
|
`any`
## toggle(token, force)
Toggles a token within the list. If `force` is not present, then the following rules are applied:
  * if the token is present, it is removed, and `false` is returned
  * if the token isn't present, it is added, and `true` is returned

If `force` is supplied, then:
  * if `true`, the token is added
  * if `false`, the token is removed

 **Returns** : `boolean` \- if the token exists in the last after the operation
**Throws** :
  * `DOMException`

**See** :
Param| Type
---|---
token
|
`string`
force
|
`boolean`
## item(index)
Return the item at the specified index, or `null` if the index is out-of-range
 **Returns** : `string` \- the item at the index, or null if index is out of range
**Throws** :
  * `DOMException`

**See** :
Param| Type
---|---
index
|
`number`
## contains(token)
Returns whether the token is in the list or not.
 **Returns** : `boolean` \- if `true`, the token is in the list, otherwise it isn't
**Throws** :
  * `DOMException`

**See** :
Param| Type
---|---
token
|
`any`
## supports(token)
Returns `true` if the token is acceptable to the list; otherwise returns `false`. If `false` is returned, passing the token would throw an error when calling any other method.
 **Returns** : `boolean` \- if `true`, the token is acceptable when calling other methods
**See** :
Param| Type
---|---
token
|
`string`
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/HTML DOM/DOMTokenList.md)
