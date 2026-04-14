---
title: "faqs"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/faqs/"
summary: "A: Since SWC are built using Web Components, they are web-compatible."
tags: ["reference-spectrum", "faqs", "Spectrum", "sp-button", "React", "clipboard"]
confidence: high
---

# reference-spectrum › faqs
### Q: What is the advantage of using SWC?
A: Since SWC are built using Web Components, they are web-compatible. You can easily port your UI into web browsers. Also, compared to Spectrum UXP Widgets, you can debug SWC like a standard Web Component.

### Q: Can I use Spectrum UXP Widgets and SWC with other frameworks such as React?
A: Yes. These components are framework agnostic, and you can use them with any framework that works with UXP. Do note, however, that some frameworks do have special idioms for working with web components, so be sure to read the documentation for your framework. Check out the [Use with React](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-spectrum/Spectrum%20UXP%20Widgets/Using%20with%20React/) section.
A React wrapper for SWC is also in progress. A sample plugin will soon be added.

### Q: Is the Spectrum UXP widget going away?
A: No, but we are no longer adding new capabilities to these widgets.

### Q: The tags for Spectrum UXP widgets and SWC look identical. How do I differentiate?
A: Certain components, such as `` and ``, are available as both - Spectrum UXP Widget and SWC. However, you should pay attention to the `import` step needed by SWC. Once imported, UXP will assume you intend to use the SWC variation.

### Q: Can Spectrum UXP widgets and SWC co-exist?
A: Yes. You can combine the two worlds seamlessly. For example,


       Header text
       Content of the banner


           Option 1
           Option 2


### Q: Are Spectrum UXP Widgets based on Web Components as well?
A: No. Although these widgets mimic the popular open-source Spectrum Web Components library, they are not built atop Web Components. In our old documentation, we had drawn parallelism with SWC because you will see a close similarity of the names and APIs between the two. Plus, the custom tags resemble the concept of Web Components in general. But, do not confuse them as Web Components.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-spectrum/faqs/index.md)
