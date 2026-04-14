---
title: "Documents"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/documents/"
summary: "A collections class allowing for array access into the application's list of documents that are currently open, while also providing familiar methods from ExtendScript, like getByName."
tags: ["classes", "documents", "Document", "Color", "async", "Promise"]
confidence: high
---

# Documents
A collections class allowing for array access into the application's list of documents that are currently open, while also providing familiar methods from ExtendScript, like `getByName`.

    // Iterate through all the documents
    app.documents.forEach(h => console.log(h.title));
## Indexable
▪ [index: _number_ ]: [_Document_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/)
Used to access the documents in the collection.

    // Iterate through all the documents
    app.documents.forEach(h => console.log(h.title));
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
length
|
 _number_
|
R
|
22.5
|
Number of [Document](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/) elements in this collection.
parent
|
|
R
|
22.5
|
The owner application of this Documents collection.
typename
|
 _string_
|
R
|
22.5
|
The name for this object collection: Documents.
## Methods
### add
22.5
 **async** : _Promise_
Create a new document.
No options will create a document of 7 x 5 inches at 300 pixels per inch. This is the same as the "Default Photoshop Size" preset.
An object with a 'preset' string parameter can be used to specify any of the other presets that come installed with Photoshop or created by users.
An object with one or more parameters can also be supplied. Any parameter missing will be set to the default of: width 2100 pixels, height 1500 pixels, resolution 300 pixels per inch, mode: @RGBColorMode and a fill of white with no transparency.

    // "Default Photoshop Size" 7x5 inches at 300ppi
    let newDoc1 = await app.documents.add();
    let newDoc2 = await app.documents.add({
       width: 800,
       height: 600,
       resolution: 300,
       mode: "RGBColorMode",
       fill: "transparent"
    });
    let newDoc3 = await app.documents.add({preset: "My Default Size 1"});
#### Parameters
Name| Type| Description
---|---|---
`options?`
|
|
@DocumentCreateOptions
### getByName
22.5
Find the first document with the matching name.
#### Parameters
Name| Type
---|---
`name`
|
 _string_
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/documents.md)
