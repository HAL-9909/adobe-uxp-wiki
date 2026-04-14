---
title: "reference spectrum"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/"
summary: "UXP supports the UI to be written in three ways using standard HTML Elements, built-in Spectrum UXP widgets, and Spectrum Web Components (recently added) But before we proceed, it's important to un..."
tags: ["reference-spectrum", "Spectrum", "sp-button", "CSS", "HTML", "debugging"]
confidence: high
---

# reference-spectrum
UXP supports the UI to be written in three ways using standard HTML Elements, built-in Spectrum UXP widgets, and Spectrum Web Components (recently added)
But before we proceed, it's important to understand some terminology
  * Spectrum - An open-source design language and guidelines provided by Adobe.
  * Web components - HTML5 Web technology lets you define custom HTML tags.
  * Adobe Spectrum Web Components (popularly known as SWC) - An open-source library that has Spectrum-styled web components.

With that in mind, let's get into the details:
  *  **HTML elements**
These are pure HTML elements following the web standards. For example, ``, `` etc. You have the flexibility to style them with your custom stylesheet. Check out the list of supported HTML [tags](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-html/) and [elements](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20Elements/).
  *  **Spectrum UXP widgets**
These are built-in Spectrum-styled UXP components. These widgets mimic the Adobe SWC library APIs and expose a subset of the functionality of the corresponding SWC.
You can use them as you would any other HTML tag. For example,
        I'm a Spectrum button
Take a look at the list of UXP-supported Spectrum widgets - [User Interface](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum%20UXP%20Widgets/User%20Interface/) and [Typography](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum%20UXP%20Widgets/Typography/)

  *  **UXP Spectrum web components**
These are the Adobe Spectrum Web Components, supported from UXP v7.0 onwards. It's built using Web Components technology.
In order to use them, you are required to install the components individually and then `import` them before using the component tag. For example,
        npm i @swc-uxp-wrappers/button
        import '@swc-uxp-wrappers/button/sp-button.js';

    I'm a SWC button
Note that although the tag appears to be identical to Spectrum UXP widgets, the way they are implemented is fundamentally different. Read on to learn more about the differences.
## Differences
Now that you know the various options, you must understand their differences and limitations
  *  **HTML elements**
Keep in mind that UXP is not a browser. It's a platform that provides the ease of using web technologies to build plugins/scripts for desktop applications. Hence, it does not support all the HTML/CSS capabilities you can use in a browser. In fact, the tags that are _not_ supported are treated like simple ``.
Do take a look at the list of HTML [elements](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-html/General/Unsupported%20Elements/), and [attributes](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-html/General/Unsupported%20Attributes/) that are _not_ supported.
  *  **Spectrum UXP widgets**
Remember that these are built-in within UXP. Therefore, they may appear to be a black-box solution that does not allow you to peek into the details during debugging or alter their behavior easily.
![Debug Spectrum UXP Widgets](https://developer.adobe.com/photoshop/uxp/2022/static/debug-sp-7fc1e3228fa1e0b6f2863907cfa30558.png)

  * **UXP Spectrum web components**
The support for SWC in UXP is more extensive. It has 30 components including some unique ones that are not available in Spectrum widgets such as table, toast, card etc. Plus, these components follow the principles of SWC and web components, which means
    1. You need to `install` and `import` individual comps before using them
    2. You can debug SWC like a regular Web Component ![Debug SWC](https://developer.adobe.com/photoshop/uxp/2022/static/debug-swc-f2338a2c91f417fb608fdb8dc2775fcc.png)

That said, you can mix and match these three offerings to suit your use case. For example, the following will work seamlessly


         Header text
         Content of the banner

      I'm a button

## What's best for you?
The choice you make depends on your use case and the stage of development you are in.
If you are looking for a ready-made Adobe Spectrum-styled UI or are just getting started with programming your UI, we recommend you start your journey with SWC. Fall back to Spectrum UXP widgets for variants in the comps that are not available yet. And use plain HTML elements when they are not available in either.
However, if you prefer vanilla HTML and don't mind undertaking the efforts of styling, use the HTML elements along with your custom stylesheet. In fact, you can build your own custom tags using Web Components.
If you are thinking of upgrading your existing UI, you should check out the new components in SWC that are not available with Spectrum UXP widgets.
Visit the following topics to learn about them in detail
  * [Spectrum Web Components](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/swc/)
  * [Spectrum UXP widgets](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum%20UXP%20Widgets/)
  * [Spectrum widgets to SWC Mapping](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum%20to%20SWC%20Mapping/)

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/index.md)
