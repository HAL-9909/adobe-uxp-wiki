---
title: "What's unsupported in UXP"
type: guide
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/unsupported/"
module: guides
tags: ["uxp_guide", "unsupported", "CSS", "HTML", "JavaScript", "limitations", "iFrame", "jQuery"]
summary: "UXP 不支持的 Web 特性清单：iFrame、HTML5 Canvas、window.location、CSS float、jQuery、Vue.js（部分可用）、data attributes、font-face，以及 JS 替代写法（stopPropagation、querySelectorAll）。"
confidence: high
---

# What's unsupported in UXP
Since UXP does not include a full-blown web browser with all the bells and whistles, there are a number of HTML and CSS features that are not currently implemented. Some of these are under development, while others (e.g., iFrames) may never appear.
Bookmark this page so you can see after each Photoshop release if anything has changed with the list below.
## Web features
  * Drag and drop (coming soon)
  * iFrames
  * HTML5 Canvas
  * `window.location` ( for loading a webpage inside a plugin)
  * data attributes and `font-face`
  * CSS `float` (use `flexbox`)

## JavaScript Frameworks and Libraries
  * jQuery
  * Vue.js (although some people have reported success)

## JavaScript workarounds
`window.event.cancelBubble = true` is not supported. Instead, use `event.stopPropagation()`
`getElementsByClassName(something)` is not supported. Instead, use `document.querySelectorAll("something")`
[![Chuck Weger](https://github.com/chuckweger.png)![Valerii Naida](https://github.com/naydav.png)![Barkin Aygun](https://github.com/baaygun.png)Last updated 10/14/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/guides/uxp_guide/unsupported/index.md)