---
title: "Quickstart guide"
type: guide
module: scripting
source: "https://developer.adobe.com/photoshop/uxp/2022/scripting/getting-started/"
summary: "UXP 脚本快速入门：创建 .psjs 文件，通过 File > Scripts > Browse 或拖拽方式运行，使用 UXP Developer Tool（UDT 1.6+）调试脚本。三步即可运行第一个脚本。"
tags: ["scripting", "getting-started", "psjs", "UDT", "debug"]
confidence: high
---

# Quickstart guide
## Creating your first script
  1. To get started, create a file and save it with a `.psjs` extension onto your computer. Example filename: `hello-world.psjs`
  2. Add the following code to that file:

    require('photoshop').core.showAlert('Hello world!')
## Run your script
There are a few different entrypoints from which you can trigger a script.
  1. Select the script to be executed from: "File Menu > Scripts > Browse"
  2. Drag and drop a .psjs file onto the Photoshop icon in Dock for Mac. For Mac and Windows, script files can be dropped onto any part of the Photoshop window that is not an open document.

## Debug your script
You can debug Photoshop scripts using the [UXP Developer Tools](https://creativecloud.adobe.com/apps/download/uxp-developer-tools) (UDT) application. If you don’t already have this application installed, you can download it from the Creative Cloud desktop application. Developers can debug scripts from UDT 1.6 onwards.
Launch the UDT app. Once you have Photoshop running, you should be able to see it under “Connected Applications”.
You should see a new “Debug Script” button inside the “Connected Applications” card. Click the button to select the script file and debug in the UDT app.
![UDT Debugging](https://developer.adobe.com/photoshop/uxp/2022/static/03585cb2db4aec0bd5c841f125a544df/bbbf7/udt_scripting.png)
[![amandahuarng](https://github.com/amandahuarng.png)](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/scripting/getting-started/index.md)
