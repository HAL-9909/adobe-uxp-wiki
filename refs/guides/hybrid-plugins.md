---
title: "Adobe UXP Hybrid Plugins"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/hybrid-plugins/"
summary: "介绍 UXP Hybrid Plugin 的概念：将 C++ 原生库与 UXP JavaScript 插件结合，用于执行计算密集型任务、集成外部流程或调用 OpenCV 等原生库。适合有 C++ 经验并希望突破纯 JS 插件性能限制的高级开发者。"
tags: ["hybrid-plugins", "C++", "native", "performance", "advanced"]
confidence: high
---

# Adobe UXP Hybrid Plugins

本页面是 UXP Hybrid Plugin 的概览入口。如果你需要在插件中执行高性能 C++ 代码、集成外部原生库，或调用 Photoshop C++ SDK，这里是起点。这是一个高级主题，需要具备 C++ 开发经验。

A UXP Hybrid plugin is a UXP plugin combined with the power of C++ native libraries. Take advantage of more performant C++ code to enhance your plugins. For instance, you can expand the capabilities of your plugin to:

- Execute computation-intensive tasks
- Integrate with existing external pipelines, processes, and executables
- Make use of other popular libraries such as OpenCV

In order to write a Hybrid plugin, you must be proficient in C++. Consider this to be an advanced topic, so make sure you have:

- Experience in writing [UXP plugins](https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/creating-your-first-plugin/)
- Experience with [UDT (UXP Developer tool)](https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/)

## UXP Hybrid Plugin vs Photoshop C++ Plugins

A UXP hybrid plugin should not be confused with a Photoshop C++ plugin built using the C++ SDK. What you choose depends upon your use case. For example, if you wish to build a Photoshop filter that appears under the Filter menu or implement a new file type, you probably should create a C++ plugin using PS CSDK. But opt for UXP Hybrid plugins if you want to write generic C++ code alongside JavaScript.

We have opened the pathway to allow a `.uxpaddon` to utilize the Photoshop C++ SDK. In this way, you create a compiled filter and bundle it with a UXP dialog to control it. Bear in mind that the filter in this example would only be known to the UXP hybrid plugin.

## Minimum Version Requirements

In order to build and test your plugins, you will need at least `Photoshop v24.2.0` and `UDT v1.7.0`. To publish and distribute your plugin, `Adobe Creative Cloud Desktop v5.10` is required.

## Releases

The SDKs are labeled with a UXP version, as the UXP hybrid plugin SDK is designed to be app-independent. In the future, you will be able to use the same SDK to build plugins for other UXP-based applications.

Announcements of new SDK releases will be made in the [Changelog section](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/changelog/). Keep in mind that updating to a new SDK version will require recompiling and republishing your plugin, and may also include changes to the minimum host app version supported. Be sure to read the instructions carefully.

However, if you choose not to use the new SDK, your plugin built with an older version of the SDK will still be forward-compatible and will continue to work in newer versions of the host application.

## See Also
- [[hybrid-plugins__getting-started]]
- [[hybrid-plugins__distribute]]
- [[hybrid-plugins__faqs]]
