---
title: "CharacterStyle"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/characterstyle/"
summary: "The Class that stores properties related to the Character panel in the Photoshop UI."
tags: ["classes", "characterstyle", "Color", "async", "Promise"]
confidence: high
---

# CharacterStyle
The Class that stores properties related to the Character panel in the Photoshop UI.
## Properties
Name| Type| Access| Default| Range| Min Version| Description
---|---|---|---|---|---|---
alternateLigatures
|
 _boolean_
|
R W
|
false
|
-
|
24.1
|
Discretionary ligatures.
antiAliasMethod
|
|
R W
|
SHARP
|
-
|
24.1
|
The text anti-aliasing
autoKerning
|
|
R W
|
METRICS
|
-
|
24.1
|
The auto kerning option to use.
baseline
|
|
R W
|
NORMAL
|
-
|
24.1
|
The text baseline.
baselineShift
|
 _number_
|
R W
|
-
|
-1296..1296
|
24.1
|
The value in pixels to use in the baseline offset of text for a 72ppi document.
capitalization
|
|
R W
|
NORMAL
|
-
|
24.1
|
The text case.
characterAlignment
|
|
R W
|
ROMAN
|
-
|
24.1
|
Character alignment. When a line of text contains different sizes of characters, you can specify how to align text to the largest characters in the line.
color
|
|
R W
|
-
|
-
|
24.1
|
The text color as a [SolidColor](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/solidcolor/) instance.
fauxBold
|
 _boolean_
|
R W
|
false
|
-
|
24.1
|
True to use Faux Bold. Setting this to true is equivalent to selecting text and clicking Faux Bold in the Character panel.
fauxItalic
|
 _boolean_
|
R W
|
false
|
-
|
24.1
|
True to use Faux Italic. Setting this to true is equivalent to selecting text and clicking Faux Italic in the Character panel.
font
|
 _string_
|
R W
|
-
|
-
|
24.1
|
The text face of the character, using the PostScript name of the font. See [TextFont](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/textfont/) and use the `postScriptName` property.
fractionalWidths
|
 _boolean_
|
R W
|
false
|
-
|
24.1
|
Use fractional widths for the text.
fractions
|
 _boolean_
|
R W
|
false
|
-
|
24.1
|
Fractions.
horizontalDiacriticPosition
|
 _number_
|
R W
|
-
|
-1000..1000
|
24.1
|
Adjust the horizontal diacritic position for Middle Eastern languages.
horizontalScale
|
 _number_
|
R W
|
-
|
0..1000
|
24.1
|
Character scaling (horizontal) in proportion to verticalScale, as a percentage value.
kashidas
|
 _boolean_
|
R W
|
true
|
-
|
24.1
|
Toggles kashidas in Middle Eastern languages.
language
|
|
R W
|
-
|
-
|
24.1
|
Language used as a basis for hyphenation rules and spelling.
leading
|
 _number_
|
R W
|
null
|
0..4999.99
|
24.1
|
The leading amount in pixels for a 72ppi document.
ligatures
|
 _boolean_
|
R W
|
true
|
-
|
24.1
|
Standard ligatures (default: true).
middleEasternDigitsType
|
|
R W
|
LTRARABIC
|
-
|
24.1
|
The text digits type to use (Middle Eastern features)
middleEasternTextDirection
|
|
R W
|
DEFAULT
|
-
|
24.1
|
The text direction (Middle Eastern features)
noBreak
|
 _boolean_
|
R W
|
false
|
-
|
24.1
|
True to disallow line breaks in this text.
ordinals
|
 _boolean_
|
R W
|
false
|
-
|
24.1
|
Ordinals.
size
|
 _number_
|
R W
|
-
|
0.01..1296
|
24.1
|
The font size in pixels for a 72ppi document.
strikeThrough
|
|
R W
|
STRIKEOFF
|
-
|
24.1
|
Whether the text is strikethrough or not.
stylisticAlternates
|
 _boolean_
|
R W
|
false
|
-
|
24.1
|
Stylistic Alternates
swash
|
 _boolean_
|
R W
|
false
|
-
|
24.1
|
Swash.
titlingAlternates
|
 _boolean_
|
R W
|
false
|
-
|
24.1
|
Titling alternates.
tracking
|
 _number_
|
R W
|
-
|
-1000..1000
|
24.1
|
The amount of uniform spacing between multiple characters. Tracking units are 1/1000 of an em space. The width of an em space is relative to the current type size. In a 1-point font, 1 em equals 1 point; in a 10-point font, 1 em equals 10 points. So for example, 100 tracking units in a 10-point font are equivalent to 1 point
underline
|
|
R W
|
NONE
|
-
|
24.1
|
The underline style to use.
useAutoLeading
|
 _boolean_
|
R W
|
-
|
-
|
24.1
|
True to use a font's built-in leading information.
verticalDiacriticPosition
|
 _number_
|
R W
|
-
|
-1000..1000
|
24.1
|
Adjust the vertical diacritic position for Middle Eastern languages.
verticalScale
|
 _number_
|
R W
|
-
|
0..1000
|
24.1
|
Character scaling (vertical) in proportion to horizontalScale, as a percentage value.
## Methods
### reset
24.1
 **async** : _Promise_
Resets the text styles of the Character panel to their default values.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/characterstyle.md)
