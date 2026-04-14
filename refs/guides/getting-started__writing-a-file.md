---
title: "Writing a file with UXP"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/writing-a-file/"
summary: "Getting Started 系列第三篇：演示如何用 uxp.storage.localFileSystem.getFileForSaving() 弹出文件保存对话框，并将图层信息写入 .tsv 文件，介绍 async/await 在 UXP 文件 API 中的必要性。"
tags: ["getting-started", "writing-a-file", "manifest", "localFileSystem", "Spectrum", "sp-button"]
confidence: high
---

# Writing a file with UXP
2022](https://developer.adobe.com/photoshop/uxp/2022/)2021](https://developer.adobe.com/photoshop/uxp/2021/)

[ Plugins ](https://developer.adobe.com/photoshop/uxp/2022/guides/)[ Photoshop API ](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/)[ UXP API ](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/)[ Scripting ](https://developer.adobe.com/photoshop/uxp/2022/scripting/)[ Design ](https://developer.adobe.com/photoshop/uxp/2022/design/)[ Community ](https://developer.adobe.com/photoshop/uxp/2022/community/)
Sign in
[Edit Profile](https://account.adobe.com/)Sign out
  * ## Getting Started
    * [Quickstart Guide](https://developer.adobe.com/photoshop/uxp/2022/guides/)
      * [Creating your first plugin](https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/creating-your-first-plugin/)
      * [Editing the document](https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/editing-the-document/)
      * [Writing a file with UXP](https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/writing-a-file/)
    * [The UXP manifest](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/manifest-v4/)
    * [Photoshop manifest](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/manifest-v4/photoshop-manifest/)
    * [Manifest v5](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/manifest-v5/)
    * [Code Samples](https://developer.adobe.com/photoshop/uxp/2022/guides/code_samples/)
    * [Developer Tool](https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/)
      * [Overview](https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/)
      * [Installation](https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/installation/)
      * [Creating your First Plugin](https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/udt-walkthrough/)
      * [Plugin Management](https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/plugin-management/)
      * [Plugin Workflows](https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/plugin-workflows/)
      * [Working with React](https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/working-with-react/)
    * [Hybrid Plugin (UXP & C++)](https://developer.adobe.com/photoshop/uxp/2022/guides/hybrid-plugins/)
      * [Getting started](https://developer.adobe.com/photoshop/uxp/2022/guides/hybrid-plugins/getting-started/)
      * [Distribute](https://developer.adobe.com/photoshop/uxp/2022/guides/hybrid-plugins/distribute/)
      * [FAQs](https://developer.adobe.com/photoshop/uxp/2022/guides/hybrid-plugins/faqs/)
    * [Legacy Extensibility](https://developer.adobe.com/photoshop/uxp/2022/guides/legacy-extensibility/)
    * [Migrating to UXP](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_for_you/)
      * [From XD](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_for_you/uxp_for_xd_devs/)
      * [From ExtendScript](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_for_you/uxp_for_extendscript_devs/)
      * [From CEP](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_for_you/uxp_for_cep_devs/)
      * [As a Newbie](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_for_you/uxp_for_newbies/)
      * [As a Web dev](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_for_you/uxp_for_web_devs/)
    * [Share](https://developer.adobe.com/photoshop/uxp/2022/guides/distribution/)
      * [Packaging Your Plugin](https://developer.adobe.com/photoshop/uxp/2022/guides/distribution/packaging-your-plugin/)
      * [Options for Distribution](https://developer.adobe.com/photoshop/uxp/2022/guides/distribution/distribution-options/)
    * [Other Topics](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/)
      * [The UXP Toolchain](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/uxp-toolchain/)
      * [Localization and Platforms](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/localization-and-platforms/)
      * [Flyout Menus](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/flyout-menus/)
      * [Plugin Icons](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/plugin-icons/)
      * [File Access](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/file-access/)
      * [Network I/O](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/network-io/)
      * [Spectrum CSS](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/spectrum-css/)
    * [How Do I...](https://developer.adobe.com/photoshop/uxp/2022/guides/how-to/)
    * [Theme Awareness](https://developer.adobe.com/photoshop/uxp/2022/guides/theme-awareness/)
    * [Debugging your Plugins](https://developer.adobe.com/photoshop/uxp/2022/guides/debugging/)

  * [Products](https://developer.adobe.com/apis/)
  * [UXP for Adobe Photoshop](https://developer.adobe.com/photoshop/uxp/2022/)
  * [Plugins](https://developer.adobe.com/photoshop/uxp/2022/guides/)
  * [Quickstart Guide](https://developer.adobe.com/photoshop/uxp/2022/guides/)
  * [Writing a file with UXP](https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/writing-a-file/)

# Writing a file with UXP
In this tutorial, you will enhance your plugin by adding a button to export a `.tsv` file that lists all your document's layers including some details.
## Prerequisites
This tutorial builds on top of the plugin from [the previous tutorial](https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/editing-the-document/).
## Step 1: Adjust the `index.html`
In this tutorial, we want to add a new function to the plugin: Exporting a `.tsv` file.
To support this in your UI, adjust your `index.html` file to include another section with another button ``:


        body {
          color: white;
          padding: 0 16px;
        }


        Layers
        Rename layers
         Rename layers to contain their opacity.
        Rename Layers
        Export Report
         Export a report of all layers in the document.
        Export Report


        body {
          color: white;
          padding: 0 16px;
        }


        Layers
        Rename layers
         Rename layers to contain their opacity.
        Rename Layers
        Export Report
         Export a report of all layers in the document.
        Export Report


The resulting panel looks like this:
![Photoshop panel with two buttons: "Rename Layers" and "Export Report"](https://developer.adobe.com/photoshop/uxp/2022/static/77e260819f32dc151297beb95e846099/86700/panel.png)
## Step 2: Add the new function to the `index.js`
To export the file, you need to do two things:
  1. create a string with the desired content of the file. This works the same as in the previous tutorials using the DOM APIs from the `window.require('photoshop')` module.
  2. Use the UXP APIs, which you can access using `window.require('uxp')`, to ask the user for a location to save the file and save a file with the desired content to that location.

Add the following code to your existing `index.js` file:

    // [...]

    async function exportReport() {
        // create the TSV string
        let tsvString = "Base name\tOpacity\tIs visible";

        const app = window.require("photoshop").app;
        app.activeDocument.layers.forEach((layer) => {
            tsvString +=
                "\n" +
                layer.name +
                "\t" +
                layer.opacity +
                "\t" +
                (layer.visible ? "yes" : "no");
        });

        // save the string to the filesystem
        const storage = window.require("uxp").storage;
        const file = await storage.localFileSystem.getFileForSaving("layers.tsv");
        await file.write(tsvString);
    }

    document.getElementById("btnExport").addEventListener("click", exportReport);

    // [...]

    async function exportReport() {
        // create the TSV string
        let tsvString = "Base name\tOpacity\tIs visible";

        const app = window.require("photoshop").app;
        app.activeDocument.layers.forEach((layer) => {
            tsvString +=
                "\n" +
                layer.name +
                "\t" +
                layer.opacity +
                "\t" +
                (layer.visible ? "yes" : "no");
        });

        // save the string to the filesystem
        const storage = window.require("uxp").storage;
        const file = await storage.localFileSystem.getFileForSaving("layers.tsv");
        await file.write(tsvString);
    }

    document.getElementById("btnExport").addEventListener("click", exportReport);
Note the `async` and `await` keywords. We need them as the UXP storage APIs are asynchronous. We therefore need to `await` their execution.
After reloading the plugin, you get presented with a file picker when clicking the _"Export Report"_ button:
![A native Windows 10 file saving dialog with a file type "TSV" and a pre-selected name "layers.tsv"](https://developer.adobe.com/photoshop/uxp/2022/static/f02df016108715816990b16bec1289ce/f9ac7/save-file-dialog.png)
Note that this uses the string passed into `getFileForSaving(defaultName)` as the default name and also derives the supported file type from it.
When you open the exported file in Excel, you can see the list of layers with their properties:
![Excel table with the columns "Base name", "Opacity", and "Is visible" and the layers as rows](https://developer.adobe.com/photoshop/uxp/2022/static/494fab272596c12a9757bb6eb6bc2868/63d17/excel-tsv-preview.png)
## Next steps
You now know how to use the APIs provided by UXP to interact with the file system. But UXP allows you to do a lot more: Performing network requests, saving preferences using `localStorage`, get operating system information, open external urls, and much more. We encourage you to take a look at [UXP's API Reference](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/) to get an overview of everything you can do.
To learn how to distribute your plugin, take a look at [Sharing Your Plugin](https://developer.adobe.com/photoshop/uxp/2022/guides/distribution/).
The UXP manifest](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/manifest-v4/)
![Zuri Klaschka](https://github.com/pklaschka.png)Last updated 2/12/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/guides/getting-started/writing-a-file/index.md)
