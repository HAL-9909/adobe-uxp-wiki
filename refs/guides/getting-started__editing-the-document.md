---
title: "Editing the document"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/editing-the-document/"
summary: "Getting Started 系列第二篇：演示如何用 executeAsModal 在模态作用域内修改图层名称，解释为什么直接赋值会报错，并展示用正则表达式避免重复追加的最佳实践。"
tags: ["getting-started", "editing-the-document", "executeAsModal", "sp-button", "Layer", "Document"]
confidence: high
---

# Editing the document
In this tutorial, you'll learn how to edit your document (more specifically, edit the layer names within your document).
## Prerequisites
To follow this tutorial, you need to have a plugin development project ready to go. If you don't have a plugin development project, yet, please first follow the [Creating your first plugin tutorial](https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/creating-your-first-plugin/).
## Step 1: Adjust the panel UI
Since the plugin no longer needs to show the layer names in its UI, we can remove some elements from the `index.html` file.
Remove the `` element, its associated styles, and rename the _"Populate Layers"_ button to _"Rename Layers"_ :


        body {
          color: white;
          padding: 0 16px;
        }


        Layers

          Rename Layers


Note that we also changed the button's `id` to `"btnRename"`. With that (after re-loading, in case you don't have UDT's _"Watch"_ function enabled), your panel should look like this:
![A Photoshop panel with a button "Rename Layers"](https://developer.adobe.com/photoshop/uxp/2022/static/a1942babd3e4a14bb5cfae6486e921d4/c0f59/panel.png)
## Step 2: Adjust the `index.js`
Next, you need to adjust the `index.js` code to match the new functionality. You might have already tried (while tinkering around) to just use something like this:

    layer.name = `${layer.name} (${layer.opacity} %)`;
While that's already close, you will run into an error stating that "Such events are only allowed from inside the modal scope":
![Chrome Developer Tools showing an error: "Uncaught Error: Event: select may modify the state of Photoshop. Such events are only allowed from inside a modal scope"](https://developer.adobe.com/photoshop/uxp/2022/static/1f41fd1df8758fb975c9221a2327216e/d75ff/modal-execution-error.png)
To open a Chrome Developer Tools window for your plugin, select _"Debug"_ in the plugin actions menu in the UXP Developer Tool.
To get this to work, you need to wrap your code in a `window.require('photoshop').core.executeAsModal(targetFunction, options)` call. This creates a context in which your plugin has exclusive access to manipulating the document and thus ensures that no changes can be made to the document while your code executes (which could result in strange errors). You need to use `executeAsModal` for any operation that could edit the document. [Learn more about modal execution](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/executeasmodal/).
Adjust your `index.js` code to look like this:

    function renameLayerNames() {
      return window.require("photoshop").core.executeAsModal(
        () => {
          // now, we have write-access

          const app = window.require("photoshop").app;

          app.activeDocument.layers.forEach((layer) => {
            layer.name = `${layer.name} (${layer.opacity} %)`;
          });
        },
        {
          commandName: "Rename layers",
        }
      );
    }

    document
      .getElementById("btnRename")
      .addEventListener("click", renameLayerNames);
When you reload your plugin using the UDT and press the new button, you can see that the layer names get adjusted accordingly:
![Photoshop Layers panel with layer names "Layer 1 \(60 %\)" and "Background \(100 %\)"](https://developer.adobe.com/photoshop/uxp/2022/static/a1cd6f74f71ce29dc3092b96a5b362cb/133cd/layer-names.png)
## Step 3: Solve problem with consecutive executions
If you already have some development experience (or pressed the _"Rename Layers"_ buttons more than one time), you might already see a problem with our implementation. While the button works perfectly for the first time, every other time, it adds another percentage to the layer name:
![A layer with the name "Layer 1 \(60 %\) \(60 %\) \(60 %\)"](https://developer.adobe.com/photoshop/uxp/2022/static/23f1556277ec5c03fed1101ac6af1b8d/561d3/layer-name-problem.png)
To fix this, change your layer loop to the following:

    // [...]
    app.activeDocument.layers.forEach((layer) => {
        // Regular Expression that searches for the layer's name
        // without a previously appended layer opacity.
        // Cf. https://regex101.com/r/iWF1Yw/1
        const regExp = /^(.*?)( \(\d+ %\))?$/;
        const baseName = layer.name.match(regExp)[1];
        layer.name = `${baseName} (${layer.opacity} %)`;
    });
    // [...]
This extracts the `baseName`, i.e., the layer name without an optional percentage after it, and always uses this as the base for the new layer name.
## Next steps
You now know how to use the Photoshop APIs to both read and write your document. As a rule of thumb, calling methods and setting properties that are declared as "Read-write" in the [Photoshop API Reference](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/) requires a modal execution context.
[In the next tutorial](https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/writing-a-file/), you will learn how to use the UXP APIs to interact with the file system and create a `.tsv` file with a list of your layers.
[![Zuri Klaschka](https://github.com/pklaschka.png)Last updated 2/15/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/guides/getting-started/editing-the-document/index.md)
