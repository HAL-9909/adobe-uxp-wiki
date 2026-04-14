---
title: "File"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Persistent File Storage/File/"
summary: "Represents a file on a file system. Provides methods for reading from and writing to the file."
tags: ["reference-js", "Modules", "uxp", "Persistent File Storage", "File", "localFileSystem"]
confidence: high
---

# reference-js › Modules › uxp › Persistent File Storage › File
Represents a file on a file system. Provides methods for reading from and writing to the file. You'll never instantiate a `File` directly; instead you'll get access via a [storage.FileSystemProvider](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Persistent%20File%20Storage/FileSystemProvider/). Keep in mind that `File` as such doesn't need a `require()` statement, however a `localFileSystem` will need it.
 **Example**

    // Get the object of a File instance
    const fs = require('uxp').storage.localFileSystem;
    const file = await fs.createEntryWithUrl("file:/Users/user/Documents/tmp"); // Gets a File instance
    console.log(file.isFile); // returns true
## isFile
Indicates that this instance is a file.
 **Example**

    if (anEntry.isFile) {
        await anEntry.read();
    }
## mode : `Symbol`
Indicates whether this file is read-only or read-write. See [readOnly](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Persistent%20File%20Storage/modes/#readonly--symbol) and [readWrite](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Persistent%20File%20Storage/modes/#readwrite--symbol).
 **Example**

    if (aFile.mode === modes.readOnly) {
        throw new Error("Can't write to a file opened as read-only.");
    }
## read(options)
Reads data from the file and returns it. The file format can be specified with the `format` option. If a format is not supplied, the file is assumed to be a text file using UTF8 encoding.
 **Returns** : `Promise` the contents of the file
Param| Type| Default| Description
---|---|---|---
options
|
`any`
|
|
[options.format]
|
`Symbol`
|
`formats.utf8`
|
The format of the file; see [utf8](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Persistent%20File%20Storage/formats/#utf8--symbol) and [binary](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Persistent%20File%20Storage/formats/#binary--symbol).
 **Example**

    const text = await myNovel.read();
 **Example**

    const data = await myNovel.read({format: formats.binary});
## write(data, options)
Writes data to a file, appending if desired. The format of the file is controlled via the `format` option, and defaults to UTF8.
 **Returns** : `Promise` \- the length of the contents written to the file
**Throws** :
  * `FileIsReadOnly` if writing to a read-only file
  * `OutOfSpace` If writing to the file causes the file system to exceed the available space (or quota)

Param| Type| Default| Description
---|---|---|---
data
|
`string` | `ArrayBuffer`
|
|
the data to write to the file
options
|
`any`
|
|
[options.format]
|
`Symbol`
|
`formats.utf8`
|
the format of the file; see [utf8](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Persistent%20File%20Storage/formats/#utf8--symbol) and [binary](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Persistent%20File%20Storage/formats/#binary--symbol).
[options.append]
|
`boolean`
|
`false`
|
if `true`, the data is written to the end of the file
 **Example**

    await myNovel.write("It was a dark and stormy night.\n");
    await myNovel.write("Cliches and tropes aside, it really was.", {append: true});
 **Example**

    const data = new ArrayBuffer();
    await aDataFile.write(data, {format: formats.binary});
## isFile(entry)
Determines if the entry is a file or not. This is safe to use even if the entry is `null` or `undefined`.
 **Returns** : `boolean` \- if `true`, the entry is a file.
Param| Type| Description
---|---|---
entry
|
`any`
|
the entry to check
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Modules/uxp/Persistent File Storage/File.md)
