---
title: "UXP for Web Developers"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_for_you/uxp_for_web_devs/"
summary: "面向熟悉 HTML/CSS/JavaScript 的 Web 开发者，说明 UXP 与普通网页开发的关键差异：必须掌握宿主应用 API，以及插件目录结构（manifest 文件和图标）的特殊要求。"
tags: ["uxp", "web-development", "manifest", "plugin-structure", "photoshop-api"]
confidence: high
---

# UXP for Web Developers

本页面面向有 HTML、CSS、JavaScript 基础的 Web 开发者，重点说明 UXP 插件开发与普通网页开发的核心差异：你不仅需要掌握前端三件套，还必须熟悉宿主应用（Photoshop/XD）的 API，并遵循特定的插件目录结构规范。

At first glance, developing for UXP in Adobe applications looks very familiar to people coming from web development. UXP uses the familiar structure of HTML, CSS, and JavaScript to build what look like web pages but are actually dialogs and panels.

It's not sufficient to know those three technologies when writing UXP plugins; as a developer, you also have to be familiar with the host application's API. This is where the Web and UXP seriously diverge. There's nothing like an application API for websites, yet to accomplish anything useful in XD, Photoshop, or any other Creative Cloud application that supports UXP, you have to know the app.

For Adobe Photoshop, the API documentation can be found [here](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/). For Adobe XD, the API documentation is [here](https://developer.adobe.com/xd/uxp/develop/reference/).

UXP plugins also have a different directory structure than typical websites. There is a required [manifest file](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/manifest-v4/) at the top level of the directory. There is also a set of icons which contains png images that are used when a panel is minimized in Photoshop. While these icons are optional for development, they are _mandatory_ for distribution; your plugin will fail submission if it lacks the proper icon structure.

## See Also
- [[uxp_for_you]]
- [[uxp_guide__uxp-misc]]
- [[uxp_guide__unsupported]]
