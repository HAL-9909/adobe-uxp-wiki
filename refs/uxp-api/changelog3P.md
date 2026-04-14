---
title: "changelog3P"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/changelog3P/"
summary: "Manifest setting| Description"
tags: ["changelog3P", "manifest", "fetch", "XMLHttpRequest", "localFileSystem", "Spectrum"]
confidence: high
since: "UXP v6.0"
---

# changelog3P
## UXP v8.1.0
### New
  * Support for [UXP Plugins in Premiere Pro v25.1 (Beta)](https://developer.adobe.com/premiere-pro/uxp/)
  * [ResizeObserver APIs](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/ResizeObserver/) to observe an element's dimension or border-box, allowing better management of automatic adjustments and providing a performant way of observing size changes of elements.
  * [IntersectionObserver APIs](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/IntersectionObserver/) to observe changes in the intersection of a target element with an ancestor element, unblocking cases for lazy loading of assets and facilitating infinite scrolling.
  * Added support for `:first-child` and `:not(:first-child)` pseudo-classes to enhance the existing `Web Component` support by allowing targeting of the desired elements
  * Support `linear-gradient` property with start and end values to align with the web.

### Fixed
  * Fixed discrepancy in default state of `enableFillAsCustomAttribute` flag (it's true by default now)
  * Fixed missing `translate` -> `y` values via UXP Dev Tool, despite being correctly applied on the elements.

## UDT v2.1.0
  * Supports UXP Plugins for Premiere Pro v25.1 (Beta)

## UXP v8.0.1
### Breaking Changes
  * `enableFillAsCustomAttribute` feature flag, introduced in UXPv7.1.0, will be turned on by default.

### Deprecations
  * Changes to Clipboard
    * [Clipboard.setContent](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Clipboard/#setcontentdata) is deprecated. Please use [Clipboard.write](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Clipboard/#writedata) instead.
    * [Clipboard.getContent](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Clipboard/#getcontent) is deprecated. Please use [Clipboard.read](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Clipboard/#read) instead.
    * Passing an `object` to [Clipboard.writeText(object)](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Clipboard/#writetexttext) is deprecated. Please use [Clipboard.write(object)](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Clipboard/#writedata) instead.
    * [Clipboard.clearContent](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Clipboard/#clearcontent) is deprecated. [Clipboard.writeText("")](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Clipboard/#writetexttext) would be an alternative.
  * Changes to VideoElement
    * Event `uxpvideoload` in [load()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLVideoElement/#load) is deprecated. Use `loadeddata` instead.
    * Event `uxpvideoplay` in [play()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLVideoElement/#play) is deprecated. Use `ended` instead.
    * Event `uxpvideocomplete` in [play()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLVideoElement/#play) is deprecated. Use `ended` instead.
    * Event `uxpvideopause` in [pause()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLVideoElement/#pause) is deprecated. Use `pause` instead.

### New
  * New components supported in Spectrum Web Components (SWC). More details [here](https://github.com/adobe/swc-uxp-wrappers/tree/main?tab=readme-ov-file#spectrum-web-components-uxp-wrappers).
    * sp-asset
    * sp-meter
    * sp-number-field
    * sp-overlay
    * sp-quick-actions
    * sp-search
    * sp-swatch
  * New command line templates to get started with SWC easily. Find details in this [section](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/swc/#command-line-templates).
  * Support for local HTML files in [WebView](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLWebViewElement/#load-local-content-onto-webview)
  * New CSS capabilities
    * scaleX() & scaleY()
    * transform-origin
    * translate property
    * `Box-shadow` property now supports `transform rotate`.
  * New feature flag `CSSNextSupport` in the manifest.json to gate the new and future CSS capability.
Manifest setting| Description
---|---
`featureFlags: {"CSSNextSupport": true}`
|
Enables all the new CSS features.
`featureFlags: {"CSSNextSupport": ["boxShadow", "transformFunctions", "transformProperties" ]}`
|
Enables only the named properties in the list.
Note that `"enableSWCSupport": true` will enable `CSSNextSupport` by default.
  * Video enhancements: Support added for [Seek Event](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLVideoElement/)
  * Support for [Navigator.language](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/language) API
  * Support for new HTMLElement APIs - [append](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLElement/#appendnodes), [prepend](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLElement/#prependnodes) and [replaceChildren](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLElement/#replacechildrennodes)
  * [Beta] Support for form reset in [HTMLFormElement](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)

### Updated
  * Upgraded Spectrum Web Components to v0.37.0. More details [here](https://github.com/adobe/swc-uxp-wrappers/tree/main?tab=readme-ov-file#spectrum-web-components-uxp-wrappers).
  * [UXP Clipboard.writeText()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Clipboard/#writetexttext) now accepts strings as input to meet standards

## UXP v7.4.0
### Updated
  * UXP Alerts ([alert](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/alert/), [prompt](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/prompt/), [confirm](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/confirm/)) have been moved back to beta due to a few inherent instabilities in this feature. While we work on addressing these issues, the feature can be accessed using the feature flag `enableAlerts` in the manifest.json file. Also, note that UXP alerts will be `available only in Plugins` and `not in scripts`.
  * Wildcards (*) at the top-level `domain` name are not allowed. Please ensure you revisit the `permissions` setup in manifest.json for [WebView](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLWebViewElement/), and network calls [XMLHttp](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/XMLHttpRequest/) [fetch](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/fetch/)
  * New doc for tracking the [mapping between Spectrum widgets and Spectrum Web Components](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum%20to%20SWC%20Mapping/) in UXP

### Fixed
  * XMP in Scripts.
  * Plugin crashes while using [fit-content](https://forums.creativeclouddeveloper.com/t/ps-2024-crashes-when-opening-my-uxp-plugin/6840/7)
  * WebView support for [file selector](https://forums.creativeclouddeveloper.com/t/macos-uxp-webview-for-photoshop-is-missing-file-selector/6843) in MacOS
  * GUID returning hashed empty string
  * Updated missing docs for pseudo-class [defined](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-css/Pseudo-classes/defined/) (Available since UXP v6.0)

## UXP v7.3.0
### New
  * [GUID](https://developer.adobe.com/./reference-js/Modules/uxp/User%20Information/UserInfo.md) for uniquely identifying a Creative Cloud User (Currently Supported only in `Photoshop`).
  * Multipart `FormData` support in [Request](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Request/) and [Response](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Response/) for `fetch`
  * [FormData](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/FormData/) now supports the following APIs
    * delete()
    * get()
    * getAll()
    * has()
    * keys()
    * set()
    * values()

### Updated
  * [FormData's append](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/FormData/#append--namevaluefilename) now supports `Blob` as additional parameter.
  * `Spectrum Web Components` support in `React` context is now available for all the 30 components.
    * Sample plugin for UXP-SWC plugin in React context can be referred [here](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/swc-uxp-react-starter)

### Fixed
  * Tab Navigation not working for several SWC Components is now fixed
  * Spacebar doesn't work on SWC Button component when reached via TAB navigation.
  * Support for `Alerts` in InDesign
    * [alert()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/alert/)
    * [prompt()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/prompt/)
    * [confirm()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/confirm/)

## UDT v2.0
### New
UXP Playground to experiment with APIs. Click on the 'Playground' tab next to 'Developer Workspace' to select an app and get started.
### Updated
Plugin actions are surfaced based on the 'Status' of your plugin in the Developer Workspace
## UXP v7.2.0
### New
  * Adobe [Extensibility Metadata Platform (XMP)](https://developer.adobe.com/./reference-js/Modules/uxp/XMP/getting-started/xmp.md) support
  * [pointer-events: none](https://developer.mozilla.org/en-US/docs/Web/CSS/pointer-events) `CSS` property
  * Support for `pseudoElement` in [getComputedStyle(element, pseudoElement)](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/getComputedStyle/) API

### Updated
  * `Spectrum Web Component` is promoted to `release` and has support for [additional list of components](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/swc/).
  * The are updates to the support matrix for Spectrum web components and its variants which is mentioned in the [support matrix](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/swc/#list-of-supported-swc)
  * `swc-uxp-wrappers` to be used to consume the components inside UXP. These wrappers are hosted on [npmjs](https://www.npmjs.com/search?q=swc-uxp-wrappers)
  * Plugin sample for [react is available](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/swc-uxp-starter) using SWC.

## UXP v7.1.0
### New
HTMLElement now supports
  * [setPointerCapture](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/Element/#setpointercapturepointerid)
  * [releasePointerCapture](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/Element/#releasepointercapturepointerid)
  * [hasPointerCapture](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/Element/#haspointercapturepointerid)
  * [dir](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLHtmlElement/#dir--string)

### Updated
  * Documentation for `shell` moved to [new location](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/shell/)

### Fixed
  * `SVGElement`: The color of the `fill` attribute using a CSS variable will resolve as per the variable value. For now, please test this fix by enabling the feature flag in your plugin manifest `"featureFlags" : { "enableFillAsCustomAttribute" : true }`. This flag will be turned on by default in the next UXP release.

    // CSS variable
    html {
      --iconColor: yellow;
    }


    // shows a yellow circle
## UXP v7.0.0
### New
  * Support for Web Components in UXP Plugins. Various HTML elements and methods have been added to support this feature.
    * Classes
      * [HTMLSlotElement](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLSlotElement/)
      * [HTMLTemplateElement](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLTemplateElement/)
    * Methods
      * [Element.assignedSlot](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/Element/#assignedslot--htmlslotelement)
      * [Element.slot](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/Element/#slot--string)
      * [Element.attachShadow](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/Element/#attachshadowinit)
      * [Element.shadowRoot](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/Element/#shadowroot--shadowroot)
      * [CustomElementRegistry.upgrade](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/CustomElementRegistry/#upgraderoot)
      * [CustomElementRegistry.whenDefined](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/CustomElementRegistry/#whendefinedname)
  * [Spectrum Web Components (Beta)](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/swc/) Support for Adobe SWC.
  * Several augmentations to the JS API set
    * Properties
      * [HTMLElement.lang](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLElement/#lang--string)
    * Classes added to the global scope
      * [TreeWalker](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/TreeWalker/)
      * [NodeFilter](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/NodeFilter/)
    * Methods
      * [Element.hasAttributes](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/Element/#hasattributes)
      * [Element.getAttributeNames](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/Element/#getattributenames)
      * [Event.composed](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Events/Event/#composed--boolean)
      * [Event.composedPath](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Events/Event/#composedpath)
      * [DocumentFragment.append](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/DocumentFragment/#appendargs)
      * [DocumentFragment.querySelector](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/DocumentFragment/#queryselectorselector)
      * [DocumentFragment.querySelectorAll](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/DocumentFragment/#queryselectorallselector)
  * New focus events to support React 16
    * [Focusin Event](https://developer.mozilla.org/en-US/docs/Web/API/Element/focusin_event)
    * [Focusout Event](https://developer.mozilla.org/en-US/docs/Web/API/Element/focusout_event)
  * HTML [2D Canvas Support](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLCanvasElement/) for Basic Shapes and Styling.
  * Alerts
    * [alert()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/alert/)
    * [prompt()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/prompt/)
    * [confirm()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/confirm/)
  * Support for [pipeThrough](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Streams/ReadableStream/#pipeThroughtransform,-options) and [tee](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Streams/ReadableStream/#tee) in ReadableStream](./reference-js/Global%20Members/Streams/ReadableStream.md). Refer to [Streams](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Streams/) for more details
  * [ImageBlob](https://developer.adobe.com/./reference-js/Global%20Members/ImageBlob/ImageBlob.md) to render an uncompressed image buffer in UXP

### Changed
  * [HTMLVideoElement](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLVideoElement/): 'metadata' is the default value for `preload` attribute
  * [FS API](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/fs/): No need for the `file://` protocol

## UXP v6.5.0
### New
  * [UXP Hybrid plugins](https://developer.adobe.com/photoshop/uxp/2022/guides/hybrid-plugins/)
  * Allow unrestricted relative paths in require from scripts
  * [getEntryWithUrl](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/Persistent%20File%20Storage/FileSystemProvider/#getentrywithurlurl) in LocalFileProvider

## UXP v6.4
### New
  * [WebView](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLWebViewElement/) for anels
  * [Path Module APIs](https://developer.adobe.com/./reference-js/Global%20Members/Path/Path.md)
  * UXP Scripts can run fsapi with full access in localFileSystem

### Bugs Fixes
  * PluginManifest parsing / Load Plugin errors not logged in UDT
  * Error shown in UDT APP logs on Plugin UnLoad
  * UXP script : file session tokens are not getting created
  * Error message and stack are empty in case of reject("error string") executed in script
  * [Win only]-Volume is being muted automatically for 3rd video in the tutorial while opening the video in Theatre mode
  * After closing the theatre mode, video's are Overlapping while scrolling up and down in DP
  * Provide an API to programmatically close dialog in pop-out/theatre mode.
  * Plugin Data folder shouldn't be created for scripts
  * Crash on exit
  * script.setResult("kSuccess") not working
  * Resource Leaks in Window Dialog on UWP
  * Privilege plugin fail to add in XD in certain cases
  * Fixed mouse/keyboard events within Webview in XD v55 and Win 10.

## UXP v6.3
### New
  * [Blob](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Blob/) APIs.
  * Blob support in Fetch API.
  * [Crypto APIs](https://developer.adobe.com/./reference-js/Global%20Members/Crypto/Crypto.md)
  * UXP Developer Tools v1.7.0 has supports for Debugging UXP Scripts in Photoshop and InDesign, refer [here](https://developer.adobe.com/photoshop/uxp/2022/scripting/getting-started/) for more details
  * UXP Developer Tools has new templates in the Create Plugin Dialog. This includes examples for using WebView and Multiple Menus in a Plugin. For more details on Webview refer [HTMLWebViewElement](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/HTMLWebViewElement/) module under `Global Members/HTML Elements` in JavaScript Reference

### Bugs Fixes
  * Plugin cannot open its own folders because version dots are rejected
  * PS crashes frequently during UDT watch reload
  * UDT Window / Bring all to Front does not work
  * UDT console closed when PS crashes or quits
  * UDT fails to launch with "sign-in required" error
  * PS crashes with empty ` `
  * Manifest v5 breaks file permissions dialog
  * Many stability Fixes and performance improvements

[![Padma Krishnamoorthy](https://github.com/padmkris123.png)Last updated 11/28/2024](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/changelog3P.md)
