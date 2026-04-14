---
title: "XMPProperty"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/XMP/XMP Classes/XMPProperty/"
summary: "This object is returned by various property accessor functions of the XMPMeta object, such as xmpmetaobj.getProperty. The read-only properties describe a metadata property."
tags: ["reference-js", "Modules", "uxp", "XMP", "XMP Classes", "XMPProperty"]
confidence: high
---

# reference-js › Modules › uxp › XMP › XMP Classes › XMPProperty
## XMPProperty()
This object is returned by various property accessor functions of the [XMPMeta object](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/XMP/XMP%20Classes/XMPMeta/), such as [xmpmetaobj.getProperty](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/XMP/XMP%20Classes/XMPMeta/#getpropertyschemans-propname-valuetype). The read-only properties describe a metadata property.
## locale : `string`
 **Read only** The language of the property value. This value is set by calls to getLocalizedText(),which assigns the language of the selected alternative text item,if an appropriate item is found.
## namespace : `string`
 **Read only** The namespace of the property; See [Schema namespace string constants](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/XMP/XMP%20Classes/XMPConst/#schema-namespace-string-constants).Typically used when browsing metadata with an [XMPIterator object](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/XMP/XMP%20Classes/XMPIterator/).
## options : `number`
 **Read only** A constant that describes the property type, 0 for a simple property.
XMPConst.PROP_IS_ARRAY - The property is an array (of type alt, bag, or seq).
XMPConst.PROP_IS_STRUCT - The property is a structure with nested fields.

## path : `number`
 **Read only** The property path, including the property name.For a simple property, the entire path is the property name.
## value : `string` | `number` | `boolean` | `XMPDateTime`
 **Read only** The value of the property, if any.Arrays and non-leaf levels of structures do not have values.
## toString()
To get the Property Value as String
 **Returns** : `string` \- The value of the property as a string.
[![Padma Krishnamoorthy](https://github.com/padmkris123.png)Last updated 9/10/2023](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Modules/uxp/XMP/XMP Classes/XMPProperty.md)
