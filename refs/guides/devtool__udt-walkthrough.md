---
title: "UXP Developer Tool — End-to-End Walkthrough"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/udt-walkthrough/"
summary: "从零开始的完整操作演示：启动 UDT、创建插件、加载到 Photoshop、使用 Watch/Debug/Package 功能，是最适合初次使用 UDT 的入门教程。"
tags: ["devtool", "walkthrough", "create-plugin", "load", "debug", "package", "getting-started"]
confidence: high
---

# UXP Developer Tool — End-to-End Walkthrough

> **摘要**：UXP Developer Tool 的完整上手教程，从启动工具到创建、加载、调试、打包插件，一步步演示整个开发工作流。

## Prerequisites

- Photoshop installed (v22.0.0+)
- UXP Developer Tool installed (see [[devtool__installation]])
- A code editor (VS Code recommended)

## Step-by-Step

### 1. Launch Photoshop and UDT

Launch both Photoshop and the UXP Developer Tool. In UDT's left pane, you should see **Adobe Photoshop** under **Connected Applications**. If not, ensure Photoshop v22+ is running.

### 2. Create a Plugin

Click **Create Plugin** and fill in:

| Field | Example Value |
|-------|--------------|
| Plugin Name | My First Plugin |
| Plugin Id | `com.yourname.myfirstplugin` |
| Plugin Version | `1.0.0` |
| Host Application | Adobe Photoshop |
| Host Application Version | `23.0.0` |
| Template | `ps-starter` (vanilla JS) |

> **IMPORTANT**: For testing, invent any ID like `com.yourname.pluginname`. For distribution, get an official ID from the [Developer Distribution portal](https://developer.adobe.com/developer-distribution/creative-cloud/docs/guides/plugin_id/).

Click **Next**, then select (or create) an empty folder for the plugin files.

### 3. Load the Plugin

Click **•••** next to your plugin → **Load**. A green notification confirms success. Your plugin panel should now appear in Photoshop.

If loading fails, a red notification appears with a **Details** link showing the error log.

### 4. Develop with Watch

Select **•••** → **Watch**. UDT will now auto-reload your plugin whenever you save changes to JS, HTML, or CSS files.

### 5. Debug

Select **•••** → **Debug** to open the Chrome-based debugger. Set breakpoints, inspect elements, view console output.

For console-only access: **•••** → **Logs**.

### 6. Package for Distribution

When ready to share: **•••** → **Package** → select output folder. The `.ccx` file is named after your plugin ID.

See [[distribution__packaging-your-plugin]] for the full distribution process.

---

## See Also
- [[devtool__plugin-management]]
- [[devtool__plugin-workflows]]
- [[getting-started__creating-your-first-plugin]]
- [[distribution__packaging-your-plugin]]
