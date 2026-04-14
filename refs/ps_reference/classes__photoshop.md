---
title: "Photoshop"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/photoshop/"
summary: "The top level application object, root of the Photoshop DOM"
tags: ["classes", "photoshop", "executeAsModal", "batchPlay", "localFileSystem", "Layer"]
confidence: high
---

# Photoshop
The top level application object, root of the Photoshop DOM

    const {app} = require('photoshop');
From here you can access open documents, tools, UI elements and run commands or menu items.
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
actionTree
|
[ _ActionSet_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/actionset/)[]
|
R
|
23.0
|
Returns the action tree shown in Actions panel, as an array of ActionSets, each containing Actions.
activeDocument
|
|
R W
|
23.0
|
The current document that has the application's focus.
backgroundColor
|
|
R W
|
23.0
|
The background color and color style for documents. [(24.2)](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/changelog/#other-fixes)
currentTool
|
|
R
|
23.0
|
Current selected tool. For now, the Tool class is an object with only an `id` field. In the future, we aim to provide tools with their own classes.
displayDialogs
|
|
R W
|
23.0
|
The dialog mode for the application, which controls what types of dialogs should be displayed when your code is interacting with Photoshop.
documents
|
|
R
|
23.0
|
A list of the documents currently open.
fonts
|
|
R
|
23.0
|
The fonts installed on this system.
foregroundColor
|
|
R W
|
23.0
|
The foreground color (used to paint, fill, and stroke selections). [(24.2)](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/changelog/#other-fixes)
preferences
|
|
R
|
24.0
|
Contains Photoshop preferences grouped into several categories similar to the Preferences dialog.
typename
|
 _string_
|
R
|
23.0
|
The class name of the referenced object: _"Photoshop"_.
## Methods
### batchPlay
23.0
 _Promise_
At the heart of all our APIs is batchPlay. It is the evolution of executeAction. It accepts ActionDescriptors deserialized from JS objects, and can play multiple descriptors sequentially without updating the UI. This API is subject to change and may be accessible in other ways in the future.
#### Parameters
Name| Type
---|---
`commands`
|
 _any_
`options`
|
 _any_
### bringToFront
23.0
 _void_
Brings application to focus, useful when your script ends, or requires an input.
### convertUnits
23.4
 _number_
Convert the given value from one unit to another. Available units are: Constants.Units.{CM, MM, INCHES, PIXELS, POINTS, PICAS}. Use [Document.resolution](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#resolution) when converting from or to PIXELS. For example, use this routine for converting a document's width from pixels to inches.

    // convert the current document's width to inches
    const exportDoc = psApp.activeDocument;
    let widthInInches = psApp.convertUnits(exportDoc.width,
                                           Constants.Units.PIXELS,
                                           Constant.Units.INCHES,
                                           exportDoc.resolution);

#### Parameters
Name| Type| Description
---|---|---
`fromValue`
|
 _number_
|
The value that is to be converted.
`fromUnits`
|
|
The unit that the fromValue is in. Use [Constants.Units](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/#units) for valid values.
`toUnits`
|
|
The unit that the return value is in. Use [Constants.Units](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/#units) for valid values.
`resolution?`
|
 _number_
|
The pixels per inch value to use when converting to and from pixel values.
### createDocument
23.0
 **async** : _Promise_
Create a new document.
No options will create a document of 7 x 5 inches at 300 pixels per inch. This is the same as the "Default Photoshop Size" preset.
An object with a 'preset' string parameter can be used to specify any of the other presets that come installed with Photoshop or created by users.
An object with one or more parameters can also be supplied. Any parameter missing will be set to the default of: width 2100 pixels, height 1500 pixels, resolution 300 pixels per inch, mode: [RGB](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/#newdocumentmode), and a fill of white with no transparency.

    // "Default Photoshop Size" 7x5 inches at 300ppi
    let defaultDoc = await app.createDocument({
      preset: "Default Photoshop Size"
    });

    let transparentDoc = await app.createDocument({
      width: 800,
      height: 600,
      resolution: 300,
      mode: "RGBColorMode",
      fill: "transparent"
    });

    const redColor = new SolidColor();
    redColor.rgb.green = 0;
    redColor.rgb.blue = 0;
    let fillColorDoc = await app.createDocument({
      mode: "RGBColorMode",
      fillColor: redColor
    });
Updates: [(26.9)](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/changelog/#photoshop-269-july-2025)
#### Parameters
Name| Type| Default value| Description
---|---|---|---
`options`
|
|
{}
|
An object literal containing the option values.
### getColorProfiles
24.1
 _string_ []
List of installed color profiles, for RGB and Gray modes.
#### Parameters
Name| Type| Default value| Description
---|---|---|---
`colorMode`
|
 _string_
|
'RGB'
|
Specify which color mode's profiles to list. (default: "RGB", options: "Gray")
### open
23.0
 **async** : _Promise_
Opens the specified document and returns the model
> *Note that this API requires a [UXPFileEntry](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Persistent%20File%20Storage/File/) object as its argument.

    // Open a file given entry
    let entry = await require('uxp').storage.localFileSystem.getFileForOpening()
    const document = await app.open(entry);

    // Show open file dialog
    const document = await app.open();
#### Parameters
Name| Type
---|---
`entry?`
|
File
### showAlert
23.0
 _Promise_
Shows an alert in Photoshop with the given message.
#### Parameters
Name| Type
---|---
`message`
|
 _string_
### updateUI
26.0
 **async** : _Promise_
Force an update to the following panels: Layers, Channels, and Paths. The primary use case is within the handler function of a slider control. Normally, the panels will not update until after the handle is released. Note: this function will have no apparent effect outside of a tracking context like a slider handle. Inside a plain loop (encapsulated in `executeAsModal`), a slight pause can be used to demonstrate the need to refresh.

        // Inside slider handler function.
        await app.activeDocument.createPixelLayer();
        await app.updateUI();
[![Chuck Weger](https://github.com/chuckweger.png)![Ash Ryan Arnwine](https://github.com/ashryanbeats.png)![Stephan Ringel](https://github.com/icaraps.png)![Barkin Aygun](https://github.com/baaygun.png)![Heewoo Ahn](https://github.com/heewooa.png)Last updated 6/24/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/photoshop.md)
