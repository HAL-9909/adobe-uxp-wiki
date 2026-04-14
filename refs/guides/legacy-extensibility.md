---
title: "Legacy Extensibility - Photoshop UXP Plugins"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/legacy-extensibility/"
summary: "介绍 Photoshop 2022 中仍受支持的三种传统扩展方式：ExtendScript、CEP 和 Native C++ 插件，并说明各自的迁移路径。"
tags: ["legacy-extensibility", "extendscript", "cep", "native-cpp", "migration", "photoshop"]
confidence: high
---

# Legacy Extensibility - Photoshop UXP Plugins

> **摘要**：本页面说明 Photoshop 2022 继续支持的三种传统扩展技术（ExtendScript、CEP、Native C++），并为希望迁移到 UXP 平台的开发者提供对应的迁移指引。

While UXP is the recommended platform for all plugin developers to build on, Photoshop 2022 continues to support legacy extensibility features.

## ExtendScript

The UXP [Photoshop DOM API](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/) aims to be the evolution of the [ExtendScript](https://www.adobe.com/devnet/photoshop/scripting.html) DOM. There are currently no plans to remove ExtendScript support from Photoshop.

Even though the ExtendScript Toolkit IDE is no longer maintained due to its reliance on 32-bit architectures, you can develop ExtendScripts using the [Visual Studio plugin for ExtendScript](https://marketplace.visualstudio.com/items?itemName=Adobe.extendscript-debug).

ExtendScript developers wishing to migrate their plugins onto the UXP platform should consult the [UXP for ExtendScript Developers](uxp_for_you__uxp_for_extendscript_devs.md).

## CEP (Common Extensibility Platform)

The [Common Extensibility Platform](https://www.adobe.io/apis/creativecloud/cep.html), introduced as a way of extending Creative Suite applications, will continue to be supported in Photoshop.

CEP developers wishing to migrate their plugins onto the UXP platform should consult the [UXP for CEP Developers](uxp_for_you__uxp_for_cep_devs.md).

## Native C++ Plugins

[Plugins using native C++](https://www.adobe.com/devnet/photoshop/sdk.html) are an important part of the Photoshop extensibility ecosystem and will continue to be supported.

A communication bridge suite was created to allow C++ plugins running under Photoshop to communicate with UXP plugins. See [Communication with C++ Plugin SDK](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/cpp-pluginsdk/).

---

## See Also
- [[uxp_for_you__uxp_for_extendscript_devs]]
- [[uxp_for_you__uxp_for_cep_devs]]
- [[uxp_for_you]]
