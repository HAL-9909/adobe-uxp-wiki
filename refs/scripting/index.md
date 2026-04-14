---
title: "UXP Scripting"
type: guide
module: scripting
source: "https://developer.adobe.com/photoshop/uxp/2022/scripting/"
summary: "UXP Scripting 模块概览：脚本（.psjs 文件）适合执行一次性自动化任务，无需 manifest 配置，比插件更轻量。与插件的核心区别：生命周期短暂、只能显示 Dialog UI、无持久存储、UXP 模块访问受限、无插件 ID。与 ExtendScript 的区别：使用现代 ES6 JavaScript（V8 引擎）。"
tags: ["scripting", "psjs", "batchPlay", "ExtendScript", "one-off", "headless"]
confidence: high
---

# UXP Scripting
UXP scripting allows developers to execute a single file to accomplish tasks in Photoshop. Unlike ExtendScript, these scripts can utilize the [UXP](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/) and [Photoshop](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/) APIs to communicate with Photoshop.
## When are scripts useful?
Scripts are mainly used to perform one-off tasks that end-users would otherwise perform manually. It is especially useful when the task is repetitive in nature, such as adding a watermark to your documents. When a script is invoked by a user, it executes a task and is unloaded by Photoshop once it’s done. If required, a dialog can be used to prompt the user for inputs. Scripts can be executed in a headless manner or with minimal UI, without the need for any manifest setup.
The biggest advantage that scripting offers is its simplicity. You can accomplish tasks in Photoshop without requiring as elaborate of a setup as that of a UXP plugin. Any script code can be reused in a UXP plugin as well.
## How is it different from UXP plugin development?
  1.  **[Lifetime](https://developer.adobe.com/photoshop/uxp/2022/scripting/how-it-works/#execution-context):** A script’s lifetime ends when it finishes executing.
  2.  **[Limited UI](https://developer.adobe.com/photoshop/uxp/2022/scripting/how-it-works/#user-interface):** Unlike plugins, scripts cannot have a panel UI. They can only create dialog UIs.
  3.  **No persistent data:** Scripts also don’t have access to persistent storage like the plugin data folder or `window.localStorage`.
  4. **[Limited access to UXP modules](https://developer.adobe.com/photoshop/uxp/2022/scripting/how-it-works/#permitted-uxp-modules):** Permissions to access UXP modules are managed by the host application and for now, only a limited number of modules are enabled. _We plan on enabling more modules with future versions._
  5.  **No identity:** UXP scripts are not supported in our distribution channels yet. Once shared, any user can use them. Plugins on the other hand are tied to a plugin ID, and procured via the CCD plugin marketplace.

## How is this different from ExtendScript scripting?
Legacy extensibility platforms supported scripting in ExtendScript. ExtendScript uses a very old version of JavaScript (ES3), while UXP uses the V8 JavaScript engine which supports ES6. Developers can write scripts while utilizing the flexibility offered by modern JavaScript.
Compared to ExtendScript, UXP scripting makes it much easier for developers to access the Photoshop DOM (thanks to the Photoshop API!). Until all significant features are available via UXP, you can use a feature called [**batchPlay**](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/batchplay/) to talk to Photoshop elements.
[![amandahuarng](https://github.com/amandahuarng.png)](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/scripting/index.md)
