---
title: "Packaging Your UXP Plugin"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/distribution/packaging-your-plugin/"
summary: "介绍如何使用 UXP Developer Tool 将插件代码打包为 .ccx 文件，包括获取插件 ID、执行打包操作、处理打包失败以及本地安装测试的完整流程。是插件发布前的必读步骤。"
tags: ["distribution", "packaging", "ccx", "manifest", "UDT"]
confidence: high
---

# Packaging Your UXP Plugin

本页面讲解如何将插件代码打包成可分发的 .ccx 文件。从获取插件 ID 到使用 UXP Developer Tool 执行打包，再到本地安装验证，覆盖了发布前的完整准备流程。

Taking your plugin code and packaging it has never been easier. UXP plugins for Photoshop are distributed in the form of a `.ccx` file. Under the hood, this is a zip file. Unless you have some special requirements, you should not be creating this zip file yourself.

**IMPORTANT**: Before you package your plugin for distribution outside your own computer, make sure you've obtained a valid ID from the [Developer Distribution portal](https://developer.adobe.com/developer-distribution/creative-cloud/docs/guides/plugin_id/). Without an id (which goes in the `id` field of your plugin's `manifest.json` file), you won't be able to distribute your plugin in the Creative Cloud Marketplace.

## Packaging with UXP Developer Tool

Using the [UXP Developer Tool](https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/), choose `Package` from the Actions menu (the ellipsis on the right side of the Developer Tool window, on the same line as your plugin name).

This shows a "Select target directory" dialog. Choose a directory where your built plugin `.ccx` file should reside.

After the `.ccx` file has been created, you should see a success message at the bottom of the Developer Tool window. If packaging fails, click on `Details` to view a window that shows why the packaging failed.

## Testing Your Packaged Plugin

Once your `.ccx` file has been built, you should test it locally before doing anything else. To install a `.ccx` file into any Creative Cloud application, double click it. This will open the Creative Cloud application, and you'll get a warning that your plugin hasn't been verified by Adobe.

Since you wrote the plugin, it's probably safe to install. Click `Install locally` and you'll see another warning. Since, in this case, _you_ are the third-party developer, it's safe to click OK. Obviously, if someone else sends you a `.ccx` file and you get this dialog, you should make sure you trust the person who sent it.

Now that you have your plugin installed, test it again to make sure the packaged version performs correctly. Then move on to [Options for Distribution](distribution__distribution-options.md) to get your plugin out into the world.

## See Also
- [[distribution__distribution-options]]
- [[distribution]]
- [[hybrid-plugins__distribute]]
