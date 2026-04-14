---
title: "Document"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/"
summary: "Represents a single Photoshop document that is currently open You can access instances of documents using one of these methods:"
tags: ["classes", "document", "executeAsModal", "batchPlay", "localFileSystem", "Layer"]
confidence: high
---

# Document
Represents a single Photoshop document that is currently open You can access instances of documents using one of these methods:

    const {app, constants} = require('photoshop');

    // The currently active document from the Photoshop object
    const currentDocument = app.activeDocument;

    // Choose one of the open documents from the Photoshop object
    const secondDocument = app.documents[1];

    // You can also create an instance of a document via a UXP File entry
    let fileEntry = require('uxp').storage.localFileSystem.getFileForOpening();
    const newDocument = await app.open('/project.psd');
## Properties
### saveAs
• **saveAs** : _object_
Save the document to a desired file type.
For operations that require a UXP File token, use the [UXP storage APIs](https://www.adobe.com/go/ps-api-uxp-filesystemprovider) to generate one.

    let entry = await require('uxp').storage.localFileSystem.getFileForSaving("target.psd");
    document.saveAs.psd(entry);

    // Save as a Copy (High JPG quality)
    document.saveAs.jpg(entryJpg, { quality: 12 }, true);

    // Save a PSB, with some options:
    document.saveAs.psb(entryPsb, { embedColorProfile: true });
#### Type declaration
Name| Type
---|---
`bmp`
|
(`entry`: File, `saveOptions?`: [_BMPSaveOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/saveoptions/bmpsaveoptions/), `asCopy`: _boolean_ ) => _Promise_
`gif`
|
(`entry`: File, `saveOptions?`: [_GIFSaveOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/saveoptions/gifsaveoptions/), `asCopy`: _boolean_ ) => _Promise_
`jpg`
|
(`entry`: File, `saveOptions?`: [_JPEGSaveOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/saveoptions/jpegsaveoptions/), `asCopy`: _boolean_ ) => _Promise_
`png`
|
(`entry`: File, `saveOptions?`: [_PNGSaveOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/saveoptions/pngsaveoptions/), `asCopy`: _boolean_ ) => _Promise_
`psb`
|
(`entry`: File, `saveOptions?`: [_PhotoshopSaveOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/saveoptions/photoshopsaveoptions/), `asCopy`: _boolean_ ) => _Promise_
`psd`
|
(`entry`: File, `saveOptions?`: [_PhotoshopSaveOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/saveoptions/photoshopsaveoptions/), `asCopy`: _boolean_ ) => _Promise_
### selection
• `Readonly` **selection** : [_Selection_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/selection/)
The object containing the document's currently active selection
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
activeChannels
|
[ _Channel_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/channel/)[]
|
R W
|
23.0
|
Currently active channels of the document. [(24.6)](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/changelog/#246-bug-fixes)
activeHistoryBrushSource
|
|
R W
|
22.5
|
The history state that history brush tool will use as its source.
activeHistoryState
|
|
R W
|
22.5
|
Currently active history state of the document.
activeLayers
|
|
R W
|
22.5
|
The selected layers in the document. [(26.9)](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/changelog/#photoshop-269-july-2025)
artboards
|
|
R
|
22.5
|
The artboards in the document
backgroundLayer
|
|
R
|
22.5
|
Background layer, if it exists.
bitsPerChannel
|
|
R W
|
23.0
|
The bits per color channel.
channels
|
|
R
|
23.0
|
All channels in the document.
cloudDocument
|
 _boolean_
|
R
|
23.0
|
Check whether this a [Photoshop cloud document](https://helpx.adobe.com/photoshop/using/cloud-documents-faq.html).
cloudWorkAreaDirectory
|
 _string_
|
R
|
23.0
|
Local directory for this cloud document.
colorProfileName
|
 _string_
|
R W
|
23.0
|
Name of the color profile. Valid only when [colorProfileType](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#colorprofiletype) is `CUSTOM` or `WORKING`, returns "None" otherwise.
colorProfileType
|
|
R W
|
23.0
|
Whether the document uses the working color profile, a custom profile, or no profile.
colorSamplers
|
|
R
|
24.0
|
The collection of ColorSamplers present in the document.
componentChannels
|
[ _Channel_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/channel/)[]
|
R
|
24.5
|
Component channels in the document. [(24.6)](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/changelog/#246-bug-fixes)
 ~~compositeChannels~~
|
[ _Channel_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/channel/)[]
|
R
|
23.0
|
Deprecated since these channels are component not composite. Use `compositeChannels` above.
countItems
|
|
R
|
24.1
|
The collection of CountItems present in the document.
guides
|
|
R
|
23.0
|
The collection of Guides present in the document.
height
|
 _number_
|
R
|
22.5
|
Document's height in pixels.
histogram
|
 _number_ []
|
R
|
23.0
|
A histogram containing the number of pixels at each color intensity level for the component channel. The array contains 256 members. Valid only when [mode](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#mode) = `DocumentMode.{RGB,CMYK,INDEXEDCOLOR}`
historyStates
|
|
R
|
22.5
|
History states of the document.
id
|
 _number_
|
R
|
22.5
|
The internal ID of this document will remain valid as long as this document is open. It can be used for batchPlay calls to refer to this document.
layerComps
|
|
R
|
24.0
|
The layer comps present in the document.
layers
|
|
R
|
22.5
|
The layers in the document at the top level of the layer/group hierarchy.
mode
|
|
R
|
23.0
|
The color mode. To change it, please use [Document.changeMode](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#changemode).
name
|
 _string_
|
R
|
23.0
|
The name of the document
path
|
 _string_
|
R
|
22.5
|
Full file system path to this document, or the identifier if it is a cloud document.
pathItems
|
|
R
|
23.3
|
The collection of paths in this document, as shown in the Paths panel.
pixelAspectRatio
|
 _number_
|
R W
|
22.5
|
The (custom) pixel aspect ratio to use.
quickMaskMode
|
 _boolean_
|
R W
|
23.0
|
The state of Quick Mask mode. If true, the app is in Quick Mask mode.
resolution
|
 _number_
|
R
|
22.5
|
Document's resolution (in pixels per inch).
saved
|
 _boolean_
|
R
|
23.0
|
True if the document has been saved since the last change.
title
|
 _string_
|
R
|
22.5
|
Document title
typename
|
 _string_
|
R
|
23.0
|
The class name of the referenced object: _"Document"_.
width
|
 _number_
|
R
|
22.5
|
Document's width in pixels.
zoom
|
 _number_
|
R
|
25.1
|
Document's zoom factor in percent.
## Methods
### calculations
24.5
 **async** : _Promise_
The Calculations command lets you blend two individual channels from one or more source images. You can then apply the results to a new image or to a new channel or selection in the active image.
Performs Image > Calculations on the document. See the [CalculationsOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/options/calculationsoptions/) object for more info and examples.

    const doc = app.activeDocument;
    const options = {
        source1: {
            document: doc,
            layer: doc.layers[0],
            channel: constants.CalculationsChannel.GRAY
            invert: true
        },
        source2: {
            document: doc,
            layer: constants.CalculationsLayer.MERGED,
            channel: doc.channels[2]
        },
        blending: constants.CalculationsBlendMode.DARKEN,
        opacity: 50,
        result: constants.CalculationsResult.NEWCHANNEL
    };
    doc.calculations(options);

Known issue: currently calculations requires having exactly one unlocked pixel layer being selected otherwise it won't work. In future there should not be any layer requirements since this cannot output into layer.
#### Parameters
Name| Type| Description
---|---|---
`calculationsOptions`
|
|
Option object for the calculations.
### changeMode
23.0
 **async** : _Promise_
Changes the color mode of the document.
#### Parameters
Name| Type
---|---
`mode`
|
`options?`
|
[ _BitmapConversionOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/conversionoptions/bitmapconversionoptions/) | [_IndexedConversionOptions_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/conversionoptions/indexedconversionoptions/)
### close
22.5
 **async** : _Promise_
Closes the document, showing a prompt to save unsaved changes if specified.
#### Parameters
Name| Type| Description
---|---|---
`saveDialogOptions`
|
|
By default, prompts a save dialog if there are unsaved changes.
### closeWithoutSaving
22.5
 _void_
Close the document, discarding all unsaved changes.
### convertProfile
23.0
 **async** : _Promise_
Changes the color profile.
`destinationProfile` must be either a string that names the color mode, or one of these below, meaning of the working color spaces or Lab color.
`"Working RGB", "Working CMYK", "Working Gray", "Lab Color"`
#### Parameters
Name| Type
---|---
`destinationProfile`
|
 _string_
`intent`
|
`blackPointCompensation?`
|
 _boolean_
`dither?`
|
 _boolean_
### createLayer
23.0
 **async** : _Promise_
General form of the kind-specific methods below. See those methods for more information.
Create a new layer of the given kind. With no arguments, a pixel layer will be created. The options object will have properties specific to the kind, though all layers share a basic set of properties common to all. The override signatures below are provided as type guardrails to help ensure the options provided match the layer kind.

    await doc.createLayer(); // defaults to pixel layer

    await doc.createLayer(
      constants.LayerKind.NORMAL, // pixel layer
      { name: "myLayer",
        opacity: 80,
        blendMode: constants.BlendMode.COLORDODGE }
    );
 _Promise_
#### Parameters
Name| Type
---|---
`kind?`
|
`options?`
|
 **async** : _Promise_
Create a new layer group.

    await doc.createLayer(
      constants.LayerKind.GROUP,
      { name: "myLayer", opacity: 80 }
    );
#### Parameters
Name| Type
---|---
`kind`
|
`options?`
|
 **async** : _Promise_
Create a new text layer.

    await doc.createLayer(
      Constants.LayerKind.TEXT,
      { name: "message", contents: "Hello World" }
    );
#### Parameters
Name| Type
---|---
`kind`
|
`options?`
|
### createLayerGroup
23.0
 **async** : _Promise_
Create a layer group using options described by [GroupLayerCreateOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/grouplayercreateoptions/).

    const myEmptyGroup = await doc.createLayerGroup()
    const myGroup = await doc.createLayerGroup({
      name: "myLayer",
      opacity: 80,
      blendMode: "colorDodge"
    });
    const nonEmptyGroup = await doc.createLayerGroup({
      name: "group",
      fromLayers: [layer1, layer2]
    });
    const selectedGroup = await doc.createLayerGroup({
      name: "group",
      fromLayers: doc.activeLayers
    });
#### Parameters
Name| Type
---|---
`options?`
|
### createPixelLayer
24.1
 **async** : _Promise_
Create a pixel layer using options described by [PixelLayerCreateOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/pixellayercreateoptions/).

    await doc.createPixelLayer({
      name: "myLayer",
      opacity: 80,
      fillNeutral: true
    });
#### Parameters
Name| Type| Description
---|---|---
`options?`
|
|
The options for creation, including general layer options and those specific to the layer kind.
### createTextLayer
24.2
 **async** : _Promise_
Create a text layer using options described by [TextLayerCreateOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/createoptions/textlayercreateoptions/).

    await doc.createTextLayer()
    await doc.createTextLayer({
      name: "myTextLayer",
      contents: "Hello, World!",
      fontSize: 32
    });
#### Parameters
Name| Type
---|---
`options?`
|
### crop
23.0
 **async** : _Promise_
Crops the document to the given bounds.
#### Parameters
Name| Type| Default value
---|---|---
`bounds`
|
|
-
`angle`
|
 _number_
|
0
`width`
|
 _number_
|
0
`height`
|
 _number_
|
0
### duplicate
23.0
 _Promise_
Creates a duplicate of the document, making the duplicate active.
The optional parameter `name` provides the name for the duplicated document.
The optional parameter `mergeLayersOnly` indicates whether to only duplicate merged layers.
#### Parameters
Name| Type
---|---
`name?`
|
 _string_
`mergeLayersOnly?`
|
 _boolean_
### duplicateLayers
23.0
 **async** : _Promise_
Duplicates given layer(s), creating all copies above the top most one in layer stack, and returns the newly created layers.

    // duplicate some layers
    const layerCopies = await document.duplicateLayers([layer1, layer3])
    layerCopies.forEach((layer) => { layer.blendMode = 'multiply' })
    // ...to another document
    const finalDoc = await photoshop.open('~/path/to/collated/image.psd')
    await document.duplicateLayers([logo1, textLayer1], finalDoc)
    await finalDoc.close(SaveOptions.SAVECHANGES)
#### Parameters
Name| Type| Description
---|---|---
`layers`
|
[ _Layer_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/)[]
|
The array of layers to duplicate.
`targetDocument?`
|
|
If specified, send the duplicates to a different document.
### flatten
22.5
 **async** : _Promise_
Flatten all layers in the document. The remaining layer will become Background.
### generativeUpscale
27.2
 **async** : _Promise_
Applies generative upscaling to the currently selected layer(s) using AI-powered upscaling technology.

    // Upscale using Firefly model with default options (2x scale)
    await document.generativeUpscale(constants.GenerativeUpscaleModel.FIREFLY);

    // Upscale using Firefly model with 4x scale
    const doc4x = await document.generativeUpscale(constants.GenerativeUpscaleModel.FIREFLY, { scale: 4 });
#### Parameters
Name| Type| Description
---|---|---
`model`
|
|
The generative upscale model to use.
`options?`
|
|
Options specific to the chosen model, e.g., `scale`.
### groupLayers
23.0
 **async** : _Promise_
Create a layer group from existing layers.

    const layers = doc.layers
    const group = await doc.groupLayers(
      [ layers[1], layers[2], layers[4] ]
    );
#### Parameters
Name| Type
---|---
`layers`
|
[ _Layer_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/)[]
### linkLayers
23.0
[ _Layer_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/)[]
Links layers together if possible, and returns a list of linked layers.
#### Parameters
Name| Type| Description
---|---|---
`layers`
|
[ _Layer_](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/)[]
|
The array of layers to link together.
### mergeVisibleLayers
23.0
 **async** : _Promise_
Merges all visible layers in the document into a single layer. In constrast to [flatten](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#flatten), `mergeVisibleLayers` will not convert the remaining layer to Background if no Background already exists. If not Background, then the name of the merged layer will be either that of the top of the selected layers or the top layer.
### paste
23.0
 **async** : _Promise_
Pastes the contents of the clipboard into the document. If the optional argument is set to true and a selection is active, the contents are pasted into the selection.
#### Parameters
Name| Type| Description
---|---|---
`intoSelection?`
|
 _boolean_
|
Whether to use an active selection as the target for the paste.
### rasterizeAllLayers
23.0
 **async** : _Promise_
Converts all layers to pixel layers.
### resizeCanvas
23.0
 **async** : _Promise_
Changes the size of the document, but does not scale the image. To scale the image size, see [resizeImage](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#resizeimage).

    // grow the canvas by 400px
    const {width, height} = await app.activeDocument;
    await document.resizeCanvas(width + 400, height + 400);
#### Parameters
Name| Type| Description
---|---|---
`width`
|
 _number_
|
Numeric value of new width in pixels.
`height`
|
 _number_
|
Numeric value of new height in pixels.
`anchor?`
|
|
Anchor point for resizing, by default will resize an equal amount on all sides.
### resizeImage
23.0
 **async** : _Promise_
Changes the size of the image by scaling the dimensions to meet the targeted number of pixels.

    await document.resizeImage(800, 600)
#### Parameters
Name| Type| Description
---|---|---
`width?`
|
 _number_
|
Numeric value of new width in pixels.
`height?`
|
 _number_
|
Numeric value of new height in pixels.
`resolution?`
|
 _number_
|
Image resolution in pixels per inch (ppi).
`resampleMethod?`
|
|
Method used during image interpolation.
`amount?`
|
 _number_
|
Numeric value that controls the amount of noise value when using preserve details 0..100.
### revealAll
23.0
 **async** : _Promise_
Expands the document to show clipped sections.
### rotate
23.0
 **async** : _Promise_
Rotates the image clockwise in given angle, expanding canvas if necessary. (Previously rotateCanvas)
#### Parameters
Name| Type
---|---
`angles`
|
 _number_
### sampleColor
24.0
 **async** : _Promise_
Returns a SolidColor object sampled from the document at the given position.

    let col = await app.activeDocument.sampleColor({x: 100, y: 100});
    console.log(col.rgb);
    // {
    //    red: 233,
    //    green: 179,
    //    blue: 135,
    //    hexValue: "E9B387"
    // }
#### Parameters
Name| Type| Description
---|---|---
`position`
|
 _object_
|
The point to sample `{x: number, y: number}`.
`position.x`
|
 _number_
|
The horizontal coordinate in pixels.
`position.y`
|
 _number_
|
The vertical coordinate in pixels.
### save
23.0
 **async** : _Promise_
Performs a save of the document. The user will be presented with a Save dialog if the file has yet to be saved on disk.

    // To save a document in the current location
    document.save()

    // Shows the save dialog
    unsavedDocument.save()
### splitChannels
23.0
 **async** : _Promise_
Splits the document channels into separate, single-channel documents.
### suspendHistory
23.0
 _Promise_
Creates a single history state encapsulating everything that is done in the callback, only for this document. All changes to the document should be done in this callback.
Note: If you make changes to any other document, those changes will not be suspended in the same history state.
The callback is passed in a SuspendHistoryContext object, which contains the current document in a variable `document`.
For more info and advanced context, see [`core.executeAsModal`](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/executeasmodal/) API, for which `suspendHistory` is a simple wrapper.

       app.activeDocument.suspendHistory(async (context) => {
           // context.document below is, in this case, `app.activeDocument`
           context.document.activeLayers[0].name = "Changed name";
       });
#### Parameters
Name| Type
---|---
`callback`
|
(`e`: SuspendHistoryContext) => _void_
`historyStateName`
|
 _string_
### trap
23.0
 **async** : _Promise_
Applies trapping to a CMYK document.
Valid only when [Document.mode](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#mode) is `Constants.DocumentMode.CMYK`
#### Parameters
Name| Type
---|---
`width`
|
 _number_
### trim
23.0
 **async** : _Promise_
Trims the area around the image according to the type of pixels given. All sides of the image are targeted by default. Optionally, the sides may be individually specified for exclusion.

    //  trim transparent pixels from only the bottom of the image
    app.activeDocument.trim(constants.TrimType.TRANSPARENT, false, false, true, false);
#### Parameters
Name| Type| Default value| Description
---|---|---|---
`trimType`
|
|
-
|
Defaults to the top left pixel color;
`top`
|
 _boolean_
|
true
|
`left`
|
 _boolean_
|
true
|
`bottom`
|
 _boolean_
|
true
|
`right`
|
 _boolean_
|
true
|
[![Kerri Shotts](https://github.com/kerrishotts.png)![Chuck Weger](https://github.com/chuckweger.png)![Stephan Ringel](https://github.com/icaraps.png)![Barkin Aygun](https://github.com/baaygun.png)![Jim Montgomery](https://github.com/JimaDobes.png)Last updated 9/27/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/document.md)
