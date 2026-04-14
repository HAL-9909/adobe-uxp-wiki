---
title: "Design - Designing a plugin experience"
type: guide
module: design
source: "https://developer.adobe.com/photoshop/uxp/2022/design/"
summary: "Design 模块首页：介绍插件的两种主要界面类型——非阻塞式 Panel（用户可同时操作画布）和阻塞式 Dialog（插件运行时禁止画布操作），并指向 UX 模式和 UI 组件两个子模块。"
tags: ["design", "UX", "panel", "dialog", "Spectrum", "index"]
confidence: high
---

# Design - Designing a plugin experience
These guidelines will help you define the best user experience for your plugin. As you create a plugin, consider different UX patterns and UI components based on your user’s workflow and the plugin action.
Plugins can interact with a user’s experience at different levels, for example, some plugins in some use cases won’t render an interface, and some will include actions that need an interface.
## Designing a plugin
 **Learn more about the types interfaces available to plugins.**
 **Plugins panel**|  **Plugins dialog**
---|---
 **non-blocking UI:** This interface is best used when the user should have access to the canvas while using the plugin.
|
 **blocking UI:** This interface is best used when the plugin needs to run an action and the user shouldn’t modify or change selection of objects on the canvas.
![Examples showing the plugins panel interface and the plugins dialog interface](https://developer.adobe.com/photoshop/uxp/2022/static/6ab3a74dfc3795f30c63e740d914da47/bbbf7/Panel_Dialog_examples.png)
## UX patterns
User experience patterns highlight UX requirements and best practices, as well as provide guidance on how to interact with your plugin users within Adobe.
## User interface
The user interface section will have information on UXP Spectrum components you can use to build your plugin interface.
[![Ash Ryan Arnwine](https://github.com/ashryanbeats.png)![Chuck Weger](https://github.com/chuckweger.png)![Kerri Shotts](https://github.com/kerrishotts.png)![Valerii Naida](https://github.com/naydav.png)![dcaiced0](https://github.com/dcaiced0.png)](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/design/index.md)
