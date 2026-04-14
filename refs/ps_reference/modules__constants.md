---
title: "Constants"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/modules/constants/"
summary: "Photoshop UXP 常量模块，包含所有枚举类型定义。涵盖 BlendMode、LayerKind、DocumentMode、ChangeMode、ResampleMethod、InterpolationMethod、SaveOptions、SelectionType 等数十个枚举，通过 require('photoshop').constants 访问。"
tags: ["modules", "constants", "enumerations", "BlendMode", "LayerKind", "DocumentMode", "ResampleMethod", "InterpolationMethod", "SaveOptions"]
confidence: high
---

# Constants
To use any constant, import the `constants` object from the photoshop module first.

    const {app, constants} = require("photoshop");

    await app.activeDocument.resizeImage(
        800, 600, 100,
        constants.InterpolationMethod.AUTOMATIC
    );
## Enumerations
### AnchorPosition
22.5
The point around which to transform an object.
This is the point that does not move when an object is rotated or resized
Name| Description
---|---
BOTTOMCENTER
|
-
BOTTOMLEFT
|
-
BOTTOMRIGHT
|
-
MIDDLECENTER
|
-
MIDDLELEFT
|
-
MIDDLERIGHT
|
-
TOPCENTER
|
-
TOPLEFT
|
-
TOPRIGHT
|
-
### AntiAlias
24.1
Method to use to smooth edges by softening the color transition between edge pixels and the background. Used in a [CharacterStyle.antiAliasMethod](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/#antialiasmethod)
Name| Description
---|---
CRISP
|
-
NONE
|
-
SHARP
|
-
SMOOTH
|
-
STRONG
|
-
### ApplyImageBlendMode
24.5
The kind of blending used in a [Layer.applyImage](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyimage) operation.
Name| Description
---|---
ADD
|
-
COLORBURN
|
-
COLORDODGE
|
-
DARKEN
|
-
DARKERCOLOR
|
-
DIFFERENCE
|
-
DIVIDE
|
-
EXCLUSION
|
-
HARDLIGHT
|
-
HARDMIX
|
-
LIGHTEN
|
-
LIGHTERCOLOR
|
-
LINEARBURN
|
-
LINEARDODGE
|
-
LINEARLIGHT
|
-
MULTIPLY
|
-
NORMAL
|
-
OVERLAY
|
-
PINLIGHT
|
-
SCREEN
|
-
SOFTLIGHT
|
-
SUBTRACT
|
-
VIVIDLIGHT
|
-
### ApplyImageChannel
24.5
Special channels used in [Layer.applyImage](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyimage).
Name| Description
---|---
CMYK
|
-
LAB
|
-
RGB
|
-
SELECTION
|
-
TRANSPARENCY
|
-
### ApplyImageLayer
24.5
Use merged layers as a source in [Layer.applyImage](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyimage).
Name| Description
---|---
MERGED
|
-
### AutoKernType
24.1
The type of kerning to use for characters. Used in [CharacterStyle.autoKerning](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/#autokerning)
Name| Description
---|---
MANUAL
|
-
METRICS
|
-
OPTICAL
|
-
### BMPDepthType
22.5
Number of bits per channel (also called pixel depth or color depth).
The number selected indicates the exponent of 2. With 8 bits per channel, we have 256 possible colors.
Name| Description
---|---
EIGHT
|
-
FOUR
|
-
ONE
|
-
SIXTEEN
|
-
THIRTYTWO
|
-
TWENTYFOUR
|
-
### Baseline
24.1
The baseline style to use in text. Used in [CharacterStyle.baseline](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/#baseline)
Name| Description
---|---
NORMAL
|
-
SUBSCRIPT
|
-
SUPERSCRIPT
|
-
### BitmapConversionType
22.5
Specifies the quality of an image you are converting to bitmap mode. Used in [BitmapConversionOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/conversionoptions/bitmapconversionoptions/)
Name| Description
---|---
CUSTOMPATTERN
|
-
DIFFUSIONDITHER
|
-
HALFTHRESHOLD
|
-
HALFTONESCREEN
|
-
PATTERNDITHER
|
-
### BitmapHalfToneType
22.5
Specifies the shape of the dots (ink deposits) in the halftone screen. Used in [BitmapConversionOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/conversionoptions/bitmapconversionoptions/)
Name| Description
---|---
CROSS
|
-
DIAMOND
|
-
ELLIPSE
|
-
LINE
|
-
ROUND
|
-
SQUARE
|
-
### BitsPerChannelType
23.0
The number of bits per color channel.
Name| Description
---|---
EIGHT
|
-
ONE
|
-
SIXTEEN
|
-
THIRTYTWO
|
-
### BlendMode
22.5
Blending mode
Name| Description
---|---
COLOR
|
-
COLORBURN
|
-
COLORDODGE
|
-
DARKEN
|
-
DARKERCOLOR
|
-
DIFFERENCE
|
-
DISSOLVE
|
-
DIVIDE
|
-
EXCLUSION
|
-
HARDLIGHT
|
-
HARDMIX
|
-
HUE
|
-
LIGHTEN
|
-
LIGHTERCOLOR
|
-
LINEARBURN
|
-
LINEARDODGE
|
-
LINEARLIGHT
|
-
LUMINOSITY
|
-
MULTIPLY
|
-
NORMAL
|
-
OVERLAY
|
-
PASSTHROUGH
|
-
PINLIGHT
|
-
SATURATION
|
-
SCREEN
|
-
SOFTLIGHT
|
-
SUBTRACT
|
-
VIVIDLIGHT
|
-
### CalculationsBlendMode
24.5
The kind of blending used in a [Document.calculations](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#calculations) operation.
Name| Description
---|---
ADD
|
-
COLORBURN
|
-
COLORDODGE
|
-
DARKEN
|
-
DARKERCOLOR
|
-
DIFFERENCE
|
-
DIVIDE
|
-
EXCLUSION
|
-
HARDLIGHT
|
-
HARDMIX
|
-
LIGHTEN
|
-
LIGHTERCOLOR
|
-
LINEARBURN
|
-
LINEARDODGE
|
-
LINEARLIGHT
|
-
MULTIPLY
|
-
NORMAL
|
-
OVERLAY
|
-
PINLIGHT
|
-
SCREEN
|
-
SOFTLIGHT
|
-
SUBTRACT
|
-
VIVIDLIGHT
|
-
### CalculationsChannel
24.5
Special channels used in [Document.calculations](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#calculations).
Name| Description
---|---
GRAY
|
-
SELECTION
|
-
TRANSPARENCY
|
-
### CalculationsLayer
24.5
Use merged layers as a source in [Document.calculations]].
Name| Description
---|---
MERGED
|
-
### CalculationsResult
24.5
The result of [Document.calculations](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#calculations) can go into a new document, a new channel in the active document, or a new selection in the active document.
Name| Description
---|---
NEWCHANNEL
|
-
NEWDOCUMENT
|
-
SELECTION
|
-
### ChangeMode
22.5
The new color profile or mode for a document, specified in [Document.changeMode](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#changemode)
NOTE: Color images must be changed to GRAYSCALE mode before you can change them to BITMAP mode.
Name| Description
---|---
BITMAP
|
-
CMYK
|
-
GRAYSCALE
|
-
INDEXEDCOLOR
|
-
LAB
|
-
MULTICHANNEL
|
-
RGB
|
-
### ChannelType
22.5
The type of a color channel.
Name| Description
---|---
COMPONENT
|
Specific to document color mode
MASKEDAREA
|
Alpha channel where color indicates masked area
SELECTEDAREA
|
Alpha channel where color indicates selected area
SPOTCOLOR
|
Alpha channel to store a spot color
### CharacterAlignment
24.1
The character alignment to use in text. Used in [CharacterStyle.characterAlignment](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/#characteralignment)
Name| Description
---|---
EMBOXBOTTOMLEFT
|
-
EMBOXCENTER
|
-
EMBOXTOPRIGHT
|
-
ICFBOTTOMLEFT
|
-
ICFBOXTOPRIGHT
|
-
ROMAN
|
-
### ColorBlendMode
23.3
The kind of blending used in a fill or stroke operation. Pass to [PathItem.fillPath](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/#fillpath)()
Name| Description
---|---
BEHIND
|
-
CLEAR
|
-
COLOR
|
-
COLORBURN
|
-
COLORDODGE
|
-
DARKEN
|
-
DARKERCOLOR
|
-
DIFFERENCE
|
-
DISSOLVE
|
-
EXCLUSION
|
-
HARDLIGHT
|
-
HARDMIXBLEND
|
-
HUE
|
-
LIGHTEN
|
-
LIGHTERCOLOR
|
-
LINEARBURN
|
-
LINEARDODGE
|
-
LINEARLIGHT
|
-
LUMINOSITY
|
-
MULTIPLY
|
-
NORMAL
|
-
OVERLAY
|
-
PINLIGHT
|
-
SATURATION
|
-
SCREEN
|
-
SOFTLIGHT
|
-
VIVIDLIGHT
|
-
### ColorModel
22.5
The color model representing the current color space of a [SolidColor](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/solidcolor/) object.
Name| Description
---|---
CMYK
|
-
GRAYSCALE
|
-
HSB
|
-
LAB
|
-
NONE
|
-
RGB
|
-
### ColorPicker
24.0
The provider of the color picker dialog. Pass to [PreferencesGeneral.colorPicker](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesgeneral/#colorpicker)
Name| Description
---|---
ADOBE
|
The Adobe Photoshop Color Picker.
OSNATIVE
|
The built-in Apple or Windows color picker.
PLUGIN
|
A plugin-provided color picker. The`pluginID` property must be provided in the [PreferencesGeneral.colorPicker](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesgeneral/#colorpicker) argument object and must contain the internal ID of the plugin as a string.
### ColorProfileType
22.5
Type of color profile used to manage a document, used in [Document.colorProfileType](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#colorprofiletype)
Name| Description
---|---
CUSTOM
|
Set for all custom profiles
NONE
|
Set when document is not color managed
WORKING
|
Set when document uses the working color profile
### CreateFields
23.5
The method used for creating fields. Pass to [Layer.applyDeInterlace](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applydeinterlace).
Name| Description
---|---
DUPLICATION
|
-
INTERPOLATION
|
-
### DepthMapSource
23.5
The source to use for the depth map. Pass to [Layer.applyLensBlur](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applylensblur)().
Name| Description
---|---
IMAGEHIGHLIGHT
|
-
LAYERMASK
|
-
NONE
|
-
TRANSPARENCYCHANNEL
|
-
### DialogModes
22.5
Controls the type of dialogs Photoshop displays during API calls
Name| Description
---|---
ALL
|
All dialogs will be shown
ERROR
|
Dialogs will be shown only if Photoshop raises an error
NONE
|
All dialogs will be hidden, and bad calls will silently fail
### Direction
22.5
Used in multiple places to represent orientation.
Orientation of a guide in [Guide.direction](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/guide/#direction)
Name| Description
---|---
HORIZONTAL
|
-
VERTICAL
|
-
### DisplacementMapType
23.5
Describes how the displacement map fits the image if the image is not the same size as the map. Pass to [Layer.applyDisplace](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applydisplace).
Name| Description
---|---
STRETCHTOFIT
|
-
TILE
|
-
### Dither
22.5
The type of dithering
Name| Description
---|---
DIFFUSION
|
-
NOISE
|
-
NONE
|
-
PATTERN
|
-
### DocumentFill
22.5
Fill methods available for the new document background
Name| Description
---|---
BACKGROUNDCOLOR
|
-
BLACK
|
-
COLOR
|
-
TRANSPARENT
|
-
WHITE
|
-
### DocumentMode
22.5
Color mode of an open document. See also [Document.mode](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#mode) and [Document.changeMode](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#changemode)
Name| Description
---|---
BITMAP
|
-
CMYK
|
-
DUOTONE
|
-
GRAYSCALE
|
-
INDEXEDCOLOR
|
-
LAB
|
-
MULTICHANNEL
|
-
RGB
|
-
### EditLogItemsType
24.0
The history log edit options. Pass to [PreferencesHistory.editLogItems](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferenceshistory/#editlogitems)
Name| Description
---|---
CONCISE
|
Includes the text that appears in the History panel in addition to the Sessions information.
DETAILED
|
Includes the text that appears in the Actions panel in addition to the Concise information. If you need a complete history of all changes made to files, choose Detailed.
SESSIONONLY
|
Keeps a record of each time you start or quit Photoshop and each time you open and close files (each image’s filename is included). Does not include any information about edits made to the file.
### ElementPlacement
22.5
Placement modes for Layer.move method
Name| Description
---|---
PLACEAFTER
|
Place below a layer, below group if group layer
PLACEATBEGINNING
|
Place at the top
PLACEATEND
|
Place at the bottom, above background if background layer exists
PLACEBEFORE
|
Place above a layer, above group if group layer
PLACEINSIDE
|
Place inside a group layer, throws error if not group layer
### EliminateFields
23.5
The type of field to eliminate. Pass to [Layer.applyDeInterlace](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applydeinterlace).
Name| Description
---|---
EVENFIELDS
|
-
ODDFIELDS
|
-
### FlipAxis
23.0
Axis (or both) to flip a layer on. Pass to [Layer.flip](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#flip)().
Name| Description
---|---
BOTH
|
-
HORIZONTAL
|
-
VERTICAL
|
-
### FontSize
24.0
Font size in panels and dialogs. Pass to [PreferencesInterface.textFontSize](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesinterface/#textfontsize)
Name| Description
---|---
LARGE
|
Large size.
MEDIUM
|
Medium size.
SMALL
|
Small size.
TINY
|
Tiny size.
### ForcedColors
22.5
The type of colors to be included the color table regardless of their usage
Name| Description
---|---
BLACKANDWHITE
|
Pure black and pure white
NONE
|
None
PRIMARIES
|
Red, green, blue, cyan, magenta, yellow, black, and white.
WEB
|
The 216 web-safe colors
### GenerativeUpscaleModel
27.2
The generative upscale model to use for AI-powered upscaling.
Pass to [Document.generativeUpscale](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#generativeupscale)()
Name| Description
---|---
FIREFLY
|
Adobe Firefly generative upscale model
### Geometry
23.5
Geometric options for shapes, such as the iris shape in the Lens Blur filter. Pass to [Layer.applyLensBlur](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applylensblur)().
Name| Description
---|---
HEPTAGON
|
-
HEXAGON
|
-
OCTAGON
|
-
PENTAGON
|
-
SQUARE
|
-
TRIANGLE
|
-
### GridLineStyle
24.0
The line style for nonprinting grids displayed over images. Pass to [PreferencesGuidesGridsAndSlices.gridStyle](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesguidesgridsandslices/#gridstyle)
Name| Description
---|---
DASHED
|
-
DOTTED
|
-
SOLID
|
-
### GridSize
24.0
The size of grid squares. Pass to [PreferencesTransparencyAndGamut.gridSize](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencestransparencyandgamut/#gridsize)
Name| Description
---|---
LARGE
|
Large grid squares.
MEDIUM
|
Medium grid squares.
NONE
|
No grid is displayed.
SMALL
|
Small grid squares.
### GuideLineStyle
24.0
The line style for nonprinting guides displayed over images. Pass to [PreferencesGuidesGridsAndSlices.guideStyle](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesguidesgridsandslices/#guidestyle)
Name| Description
---|---
DASHED
|
-
SOLID
|
-
### Intent
22.5
The rendering intent to use when converting from one color space to another with [Document.convertProfile](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#convertprofile)
Name| Description
---|---
ABSOLUTECOLORIMETRIC
|
-
PERCEPTUAL
|
-
RELATIVECOLORIMETRIC
|
-
SATURATION
|
-
### InterpolationMethod
24.0
The method to use for bitmap interpolation.
Pass to
  * [PreferencesGeneral.imageInterpolation](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesgeneral/#imageinterpolation)
  * [Layer.scale](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#scale)()
  * [Layer.skew](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#skew)()
  * [Layer.rotate](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#rotate)()
  * [Selection.resizeBoundary](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/selection/#resizeboundary)()
  * [Selection.rotateBoundary](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/selection/#rotateboundary)()

Name| Description
---|---
AUTOMATIC
|
Choose best bicubic option automatically
BICUBIC
|
Bicubic interpolation
BICUBICSHARPER
|
Apply a sharpening mask
BICUBICSMOOTHER
|
Apply a smoothing mask
BILINEAR
|
Bilinear interpolate
NEARESTNEIGHBOR
|
Determine value based on nearest neighbor
### JPEGFormatOptions
22.5
The option with which to save a JPEG file.
Name| Description
---|---
OPTIMIZEDBASELINE
|
Optimized color and a slightly reduced file size.
PROGRESSIVE
|
Displays a series of increasing detailed scans as the image downloads.
STANDARDBASELINE
|
Format recognized by most web browsers.
### Justification
24.1
The placement of paragraph text within the bounding box. Used in [ParagraphStyle.justification](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/paragraphstyle/#justification)
Name| Description
---|---
CENTER
|
-
CENTERJUSTIFIED
|
-
FULLYJUSTIFIED
|
-
LEFT
|
-
LEFTJUSTIFIED
|
-
RIGHT
|
-
RIGHTJUSTIFIED
|
-
### KashidaWidthType
24.1
The width of kashida (tatweel) character Used in [ParagraphStyle.kashidaWidth](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/paragraphstyle/#kashidawidth)
Name| Description
---|---
LONG
|
-
MEDIUM
|
-
NONE
|
-
SHORT
|
-
STYLISTIC
|
-
### Kinsoku
24.1
Line breaking rules in Japanese text Used in [ParagraphStyle.kinsoku](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/paragraphstyle/#kinsoku)
Name| Description
---|---
JISMAXIMUM
|
-
JISWEAK
|
-
NONE
|
-
### LabelColors
22.5
Options for layer list label colors
Name| Description
---|---
BLUE
|
-
GRAY
|
-
GREEN
|
-
NONE
|
-
ORANGE
|
-
RED
|
-
VIOLET
|
-
YELLOW
|
-
### Language
24.1
The language to use for text. Used in [CharacterStyle.language](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/#language)
Name| Description
---|---
ARABIC
|
-
BANGLAINDIA
|
-
BRAZILLIANPORTUGUESE
|
-
BULGARIAN
|
-
BURMESE
|
-
CANADIANFRENCH
|
-
CATALAN
|
-
CHINESE
|
-
CROATIAN
|
-
CZECH
|
-
DANISH
|
-
DUTCH
|
-
ENGLISHCANADA
|
-
ENGLISHUK
|
-
ENGLISHUSA
|
-
ESTONIAN
|
-
FINNISH
|
-
FRENCH
|
-
GERMAN
|
-
GERMAN1996
|
-
GREEK
|
-
GUJARATI
|
-
HEBREW
|
-
HINDI
|
-
HUNGARIAN
|
-
ICELANDIC
|
-
INDONESIAN
|
-
ITALIAN
|
-
JAPANESE
|
-
KANNADA
|
-
KHMER
|
-
LAO
|
-
LATVIAN
|
-
LITHUANIAN
|
-
MALAYALAM
|
-
MARATHI
|
-
NORWEGIAN
|
-
NYNORSKNORWEGIAN
|
-
ODIA
|
-
OLDDUTCH
|
-
OLDGERMAN
|
-
OLDSWISSGERMAN
|
-
POLISH
|
-
PORTUGUESE
|
-
PUNJABI
|
-
ROMANIAN
|
-
RUSSIAN
|
-
SERBIAN
|
-
SINHALESE
|
-
SLOVAK
|
-
SLOVENIAN
|
-
SPANISH
|
-
SWEDISH
|
-
SWISSGERMAN
|
-
TAMIL
|
-
TELUGU
|
-
THAI
|
-
TURKISH
|
-
UKRAINIAN
|
-
### LayerKind
22.5
Kinds of document layers, including adjustment layers. Grain and Clarity are new in Photoshop 27.4.
Name| Description
---|---
BLACKANDWHITE
|
Black & White adjustment
BRIGHTNESSCONTRAST
|
Brightness/Contrast adjustment
CHANNELMIXER
|
Channel Mixer adjustment
CLARITY
|
Clarity and dehaze adjustment
COLORBALANCE
|
Color Balance adjustment
COLORLOOKUP
|
Color Lookup adjustment
CURVES
|
Curves adjustment
EXPOSURE
|
Exposure adjustment
GRADIENTFILL
|
Gradient
GRADIENTMAP
|
Gradient Map adjustment
GRAIN
|
Grain adjustment
GROUP
|
Layer group
HUESATURATION
|
Hue/Saturation adjustment
INVERSION
|
Invert adjustment
LAYER3D
|
3D
LEVELS
|
Levels adjustment
NORMAL
|
Raster (pixel)
PATTERNFILL
|
Pattern
PHOTOFILTER
|
Photo Filter adjustment
POSTERIZE
|
Posterize adjustment
SELECTIVECOLOR
|
Selective Color adjustment
SMARTOBJECT
|
Smart object
SOLIDFILL
|
Solid Color
TEXT
|
Text
THRESHOLD
|
Threshold adjustment
VIBRANCE
|
Color and vibrance adjustment
VIDEO
|
Video
### LensType
23.5
The type of Lens to use. Pass to [Layer.applyLensFlare](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applylensflare)().
Name| Description
---|---
MOVIEPRIME
|
-
PRIME105
|
-
PRIME35
|
-
ZOOMLENS
|
-
### MatteColor
22.5
The color to use to fill anti-aliased edges adjacent to transparent areas of the image. When transparency is turned off for an image, the matte color is applied to transparent areas.
Name| Description
---|---
BACKGROUND
|
-
BLACK
|
-
FOREGROUND
|
-
NETSCAPE
|
-
SEMIGRAY
|
-
WHITE
|
-
### MaximizeCompatibility
24.0
The permission state for queries. Pass to [PreferencesFileHandling.maximizeCompatibility](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesfilehandling/#maximizecompatibility)
Name| Description
---|---
ALWAYS
|
Always maximize compatibility.
ASK
|
Always ask about maximize compatibility.
NEVER
|
Never ask about maximize compatibility.
### MiddleEasternDigitsType
24.1
Digit type to use in text (Middle Eastern features). Used in [CharacterStyle.middleEasternDigitsType](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/#middleeasterndigitstype)
Name| Description
---|---
FARSI
|
-
HINDI
|
-
LTRARABIC
|
-
RTLARABIC
|
-
### MiddleEasternTextDirection
24.1
Text flow direction (Middle Eastern features). Used in [CharacterStyle.middleEasternTextDirection](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/#middleeasterntextdirection)
Name| Description
---|---
DEFAULT
|
-
LEFTTORIGHT
|
-
RIGHTTOLEFT
|
-
### Mojikumi
24.1
Spacing between punctuation, symbols, numbers, and other character classes in Japanese text Used in [ParagraphStyle.mojikumi](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/paragraphstyle/#mojikumi)
Name| Description
---|---
NONE
|
-
SET1
|
-
SET2
|
-
SET3
|
-
SET4
|
-
### NewDocumentMode
22.5
Color Modes available for new document
Name| Description
---|---
BITMAP
|
-
CMYK
|
-
GRAYSCALE
|
-
LAB
|
-
RGB
|
-
### NoiseDistribution
23.5
Distribution model to use when applying an Add Noise filter. Pass to [Layer.applyAddNoise](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyaddnoise).
Name| Description
---|---
GAUSSIAN
|
-
UNIFORM
|
-
### OffsetUndefinedAreas
23.5
Method to use to fill the empty space left by offsetting an image or selection. Pass to [Layer.applyOffset](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyoffset)()
Name| Description
---|---
REPEATEDGEPIXELS
|
-
SETTOBACKGROUND
|
-
WRAPAROUND
|
-
### OperatingSystem
22.5
The target operating system in [BMPSaveOptions](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/objects/saveoptions/bmpsaveoptions/).
Name| Description
---|---
OS2
|
-
WINDOWS
|
-
### Orientation
24.1
Used in multiple places to represent orientation e.g., [TextItem.orientation](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/textitem/#orientation)
Name| Description
---|---
HORIZONTAL
|
-
VERTICAL
|
-
### OtherCursors
24.0
The style of the cursors for the following tools: Marquee, Lasso, Polygonal Lasso, Magic Wand, Crop, Slice, Patch Eyedropper, Pen, Gradient, Line, Paint Bucket, Magnetic Lasso, Magnetic Pen, Freeform Pen, Measure, and Color Sampler. Pass to [PreferencesCursors.otherCursors](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencescursors/#othercursors)
Name| Description
---|---
PRECISE
|
Use crosshair cursors for tools.
STANDARD
|
Use small iconic cursors for tools.
### PNGMethod
22.5
Compression method for saving a PNG file
Name| Description
---|---
MODERATE
|
-
QUICK
|
-
THOROUGH
|
-
### PaintingCursors
24.0
The style of the cursors for the following tools: Eraser, Pencil, Paintbrush, Healing Brush, Rubber Stamp, Pattern Stamp, Smudge, Blur, Sharpen, Dodge, Burn, Sponge. Pass to [PreferencesCursors.paintingCursors](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencescursors/#paintingcursors)
Name| Description
---|---
BRUSHSIZE
|
Displays cursors as brush shapes representing the size of the current brush where boundaries have 50% brush opacity
FULLSIZE
|
Use the full size of the brush regardless of brush opacity
PRECISE
|
Use crosshair cursors when painting.
STANDARD
|
Use small iconic cursors when painting.
### Palette
22.5
The palette type to use
Name| Description
---|---
EXACT
|
-
LOCALADAPTIVE
|
-
LOCALPERCEPTUAL
|
-
LOCALSELECTIVE
|
-
MACOSPALETTE
|
-
MASTERADAPTIVE
|
-
MASTERPERCEPTUAL
|
-
MASTERSELECTIVE
|
-
PREVIOUSPALETTE
|
-
UNIFORM
|
-
WEBPALETTE
|
-
WINDOWSPALETTE
|
-
### ParagraphFeatures
24.1
The paragraph features to use in text. Used in [ParagraphStyle.features](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/paragraphstyle/#features)
Name| Description
---|---
DEFAULT
|
-
EASTASIAN
|
-
MIDDLEASTERN
|
-
### ParagraphLayout
24.1
The paragraph layout to use in text. Used in [ParagraphStyle.layoutMode](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/paragraphstyle/#layoutmode)
Name| Description
---|---
LATINEASTASIAN
|
-
WORLDREADY
|
-
### PathKind
23.5
The type of a [PathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/)
Name| Description
---|---
CLIPPINGPATH
|
-
DUPLICATE
|
-
INTERPOLATE
|
-
NORMALPATH
|
-
TEXTMASK
|
-
VECTORMASK
|
-
WORKPATH
|
-
### PointKind
23.3
The role a [PathPoint](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathpoint/) plays in a [PathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/)
Name| Description
---|---
CORNERPOINT
|
-
SMOOTHPOINT
|
-
### PointType
24.0
The point/pica size: either 72 or 72.27 points per inch. Pass to [PreferencesUnitsAndRulers.pointSize](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesunitsandrulers/#pointsize)
Name| Description
---|---
POSTSCRIPT
|
72 points per inch.
TRADITIONAL
|
72.27 points per inch.
### PolarConversionType
23.5
The kind of polar conversion. Pass to [Layer.applyPolarCoordinates](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applypolarcoordinates)().
Name| Description
---|---
POLARTORECTANGULAR
|
The distortion applied will take the input pixel grid as polar coordinates and convert them to rectangular coordinates.
RECTANGULARTOPOLAR
|
The distortion applied will take the input pixel grid as rectangular coordinates and convert them to polar coordinates.
### PreserveShape
23.5
Favor the promotion of either corners or curves. Pass to [Layer.applyMaximum](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applymaximum)() and [Layer.applyMinimum](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyminimum)().
Name| Description
---|---
ROUNDNESS
|
-
SQUARENESS
|
-
### RasterizeType
22.5
The type of layer to get rasterized.
Name| Description
---|---
ENTIRELAYER
|
-
FILLCONTENT
|
-
LAYERCLIPPINGPATH
|
-
LAYERSTYLE
|
-
LINKEDLAYERS
|
-
PLACED
|
-
SHAPE
|
-
TEXTCONTENTS
|
-
VECTORMASK
|
-
VIDEO
|
-
### ResampleMethod
22.5
The method to use for document interpolation
Pass to [Document.resizeImage](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#resizeimage)()
Name| Description
---|---
AUTOMATIC
|
Choose best bicubic option automatically
BICUBIC
|
Bicubic interpolation
BICUBICSHARPER
|
Apply a sharpening mask
BICUBICSMOOTHER
|
Apply a smoothing mask
BILINEAR
|
Bilinear interpolate
DEEPUPSCALE
|
Using deep learning, predict what the picture will look like larger.
NEARESTNEIGHBOR
|
Determine value based on nearest neighbor
NONE
|
Changes image resolution value without affecting document dimension **Currently unsupported**
PRESERVEDETAILS
|
Attempt to preserve details by using machine learning
### RippleSize
23.5
The size of undulations. Pass to [Layer.applyRipple](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyripple)().
Name| Description
---|---
LARGE
|
-
MEDIUM
|
-
SMALL
|
-
### RulerUnits
24.0
The measurement unit for ruler increments. Pass to [PreferencesUnitsAndRulers.rulerUnits](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesunitsandrulers/#rulerunits)
Name| Description
---|---
CENTIMETERS
|
-
INCHES
|
-
MILLIMETERS
|
-
PERCENT
|
-
PICAS
|
-
PIXELS
|
-
POINTS
|
-
### SampleSize
24.0
Sample size for the EyeDropper tool and ColorSampler instances.
Name| Description
---|---
POINTSAMPLE
|
-
SAMPLE101X101
|
-
SAMPLE11X11
|
-
SAMPLE31X31
|
-
SAMPLE3X3
|
-
SAMPLE51X51
|
-
SAMPLE5X5
|
-
### SaveLogItemsType
24.0
Options for logging the history items. Pass to [PreferencesHistory.saveLogItems](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferenceshistory/#savelogitems)
Name| Description
---|---
LOGFILE
|
Save history log in a text file.
LOGFILEANDMETADATA
|
Save history log in file metadata and a text file.
METADATA
|
Save history log in file metadata.
### SaveMethod
22.5
The type of save operation.
Name| Description
---|---
SAVE
|
Saves the current document at the current format.
SAVEAS
|
Changes the format of document, changing the file.
SAVEASCOPY
|
Creates a copy of the document in the new format.
### SaveOptions
22.5
The policy for handling new changes upon closing a document.
Name| Description
---|---
DONOTSAVECHANGES
|
Will close document without saving, discarding changes
PROMPTTOSAVECHANGES
|
Will ask the user if they'd like to save changes, blocking the script
SAVECHANGES
|
Will save all existing changes before closing, prompting if document is not saved yet
### SavePreview
24.0
The application's behavior regarding image previews. Pass to [PreferencesFileHandling.imagePreviews](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesfilehandling/#imagepreviews)
Name| Description
---|---
ALWAYSSAVE
|
Always save the item with the file.
ASKWHENSAVING
|
Prompt the user whether to save the item with the file.
NEVERSAVE
|
Never save the item with the file.
### SelectionType
23.3
The selection behavior when a selection already exists. Used in [PathItem.makeSelection](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/#makeselection)(), [Selection.saveTo](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/selection/#saveto)() and [Selection.load](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/selection/#load)()
Name| Description
---|---
DIMINISH
|
Remove the selection from the already selected area
EXTEND
|
Add the selection to an already selected area
INTERSECT
|
Make the selection only the area where the new selection intersectes the already selected area
REPLACE
|
Replace the selected area
### ShapeOperation
23.3
How to combine the shapes if the destination path already has a selection.
Set for [SubPathInfo.operation](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathinfo/#operation), stored in the resulting [SubPathItem](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/subpathitem/)
Name| Description
---|---
SHAPEADD
|
-
SHAPEINTERSECT
|
-
SHAPESUBTRACT
|
-
SHAPEXOR
|
-
### SmartBlurMode
23.5
The method to use for smart blurring. Pass to [Layer.applySmartBlur](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applysmartblur)().
Name| Description
---|---
EDGEONLY
|
-
NORMAL
|
-
OVERLAYEDGE
|
-
### SmartBlurQuality
23.5
The smart blur quality. Pass to [Layer.applySmartBlur](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applysmartblur)().
Name| Description
---|---
HIGH
|
-
LOW
|
-
MEDIUM
|
-
### SpherizeMode
23.5
The curve (or stretch shape) to use for the distortion. Pass to [Layer.applySpherize](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyspherize)().
Name| Description
---|---
HORIZONTAL
|
-
NORMAL
|
-
VERTICAL
|
-
### StrikeThrough
24.1
The text strikethrough style to use in text. Used in [CharacterStyle.strikeThrough](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/#strikethrough)
Name| Description
---|---
STRIKEBOX
|
-
STRIKEHEIGHT
|
-
STRIKEOFF
|
-
### TextCase
24.1
The capitalization style to use in text. Used in [CharacterStyle.capitalization](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/#capitalization)
Name| Description
---|---
ALLCAPS
|
-
NORMAL
|
-
SMALLCAPS
|
-
### TextureType
23.5
The type of texture or glass surface image to load for a texturizer or glass filter. Pass to [Layer.applyGlassEffect](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyglasseffect)().
Name| Description
---|---
BLOCKS
|
-
CANVAS
|
-
FROSTED
|
-
TINYLENS
|
-
### ToolType
23.3
The tool to use with [PathItem.strokePath](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/pathitem/#strokepath)()
Name| Description
---|---
ARTHISTORYBRUSH
|
-
BACKGROUNDERASER
|
-
BLUR
|
-
BRUSH
|
-
BURN
|
-
CLONESTAMP
|
-
COLORREPLACEMENTTOOL
|
-
DODGE
|
-
ERASER
|
-
HEALINGBRUSH
|
-
HISTORYBRUSH
|
-
PATTERNSTAMP
|
-
PENCIL
|
-
SHARPEN
|
-
SMUDGE
|
-
SPONGE
|
-
### TrimType
23.0
Type of pixels to trim around an image, passed to [Document.trim](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/document/#trim).
Name| Description
---|---
BOTTOMRIGHT
|
The color of the pixel in the bottom right corner of the image.
TOPLEFT
|
The color of the pixel in the top left right corner of the image.
TRANSPARENT
|
Fully transparent pixels.
### TypeInterfaceFeatures
24.0
Options for changing user interface of Character and Paragraph panels. This option is not in Preferences dialog but instead it is located in: Main menu > Type > Language Options Pass to [PreferencesType.showTextFeatures](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencestype/#showtextfeatures)
Name| Description
---|---
DEFAULT
|
-
EASTASIAN
|
-
MIDDLEEASTERN
|
-
### TypeUnits
24.0
The measurement unit for type. Pass to [PreferencesUnitsAndRulers.typeUnits](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesunitsandrulers/#typeunits)
Name| Description
---|---
MILLIMETERS
|
-
PIXELS
|
-
POINTS
|
-
### UndefinedAreas
23.5
How to treat undistorted areas or areas left blank in an image to which a filter in the Distort category has been applied. Pass to [Layer.applyDisplace](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applydisplace)(), [Layer.applyShear](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyshear)(), [Layer.applyWave](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applywave)()
Name| Description
---|---
REPEATEDGEPIXELS
|
-
WRAPAROUND
|
-
### Underline
24.1
The underline style to use in text. Used in [CharacterStyle.underline](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/#underline)
Name| Description
---|---
LEFTINVERTICAL
|
-
NONE
|
-
RIGHTINVERTICAL
|
-
### Units
23.4
Valid Units for convertUnits method, used in [Photoshop.convertUnits](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/photoshop/#convertunits)
Name| Description
---|---
CM
|
-
INCHES
|
-
MM
|
-
PICAS
|
-
PIXELS
|
-
POINTS
|
-
### WarpStyle
24.1
The warp style to use with Text. Used in a [WarpStyle.style](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/warpstyle/#style)
Name| Description
---|---
ARC
|
-
ARCH
|
-
ARCLOWER
|
-
ARCUPPER
|
-
BULGE
|
-
FISH
|
-
FISHEYE
|
-
FLAG
|
-
INFLATE
|
-
NONE
|
-
RISE
|
-
SHELLLOWER
|
-
SHELLUPPER
|
-
SQUEEZE
|
-
TWIST
|
-
WAVE
|
-
### WaveType
23.5
The type of wave. Pass to [Layer.applyWave](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applywave)().
Name| Description
---|---
SINE
|
-
SQUARE
|
-
TRIANGULAR
|
-
### ZigZagType
23.5
The method of zigzagging. Pass to [Layer.applyZigZag](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/layer/#applyzigzag)().
Name| Description
---|---
AROUNDCENTER
|
-
OUTFROMCENTER
|
-
PONDRIPPLES
|
-
[![Barkin Aygun](https://github.com/baaygun.png)![Heewoo Ahn](https://github.com/heewooa.png)Last updated 6/24/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/modules/constants.md)
