---
title: "HTMLSlotElement"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/HTML Elements/HTMLSlotElement/"
summary: "A string used to get and set slot's name."
tags: ["reference-js", "Global Members", "HTML Elements", "HTMLSlotElement", "HTML"]
confidence: high
---

# reference-js › Global Members › HTML Elements › HTMLSlotElement
## name : `string`
A string used to get and set slot's name.
 **See** : [HTMLSlotElement - name](https://developer.mozilla.org/en-US/docs/Web/API/HTMLSlotElement/name)
## assignedNodes(options)
returns a sequence of the nodes assigned to this slot. If options object is used with flatten: "true", If slottables is the empty list, then append each slottable child of slot, in tree order, to slottables.
Refer [find-flattened-slotables](https://dom.spec.whatwg.org/#find-flattened-slotables)
 **Returns** : `Array` \- An array of nodes
**See** : [HTMLSlotElement - assignedNodes](https://developer.mozilla.org/en-US/docs/Web/API/HTMLSlotElement/assignedNodes)
Param| Type| Description
---|---|---
options
|
`Object`
|
An object that sets options for the nodes to be returned
 **Properties**
Name| Type| Description
---|---|---
options.flatten
|
`boolean`
|
A boolean value indicating whether to return the assigned nodes of any available child `slot` elements (true) or not (false). Defaults to false.
## assignedElements(options)
returns a sequence of the elements assigned to this slot. If options object is used with flatten: "true", If slottables is the empty list, then append each slottable child of slot, in tree order, to slottables.
Refer [find-flattened-slotables](https://dom.spec.whatwg.org/#find-flattened-slotables)
 **Returns** : `Array` \- An array of elements
**See** : [HTMLSlotElement - assignedElements](https://developer.mozilla.org/en-US/docs/Web/API/HTMLSlotElement/assignedElements)
Param| Type| Description
---|---|---
options
|
`Object`
|
An object that sets options for the elements to be returned
 **Properties**
Name| Type| Description
---|---|---
options.flatten
|
`boolean`
|
A boolean value indicating whether to return the assigned elements of any available child `` elements (true) or not (false). Defaults to false
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/HTML Elements/HTMLSlotElement.md)
