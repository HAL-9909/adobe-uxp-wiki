---
title: "Plugin Workflows in UXP Developer Tool"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/plugin-workflows/"
summary: "详细说明 UXP Developer Tool 中 ••• Actions 菜单的所有操作：Load、Reload、Watch、Debug、Logs、Package、Open Folder 及高级选项配置。"
tags: ["devtool", "load", "reload", "watch", "debug", "package", "workflow"]
confidence: high
---

# Plugin Workflows in UXP Developer Tool

> **摘要**：开发过程中最常用的工具操作参考。所有功能通过每个插件右侧的 **•••** Actions 菜单访问。

All features below are accessed via the **•••** / **Actions** dropdown for each plugin.

## Load

Loads the plugin into the host application (Photoshop). Plugins are **not** automatically loaded when added to the workspace.

- ✅ Green notification = loaded successfully
- ❌ Red notification + **Details** link = load failed (click Details to see logs)

> **Note**: If Photoshop is in a modal state (dialog open, crop not committed, etc.), the plugin won't load and you'll receive no feedback. Exit the modal state first.

> **Note**: After changing `manifest.json`, use **Load** (not Reload) to pick up manifest changes.

## Reload

Reloads the plugin's code and restarts execution. Does **not** reload the manifest.

## Watch

Watches the plugin folder for file changes and auto-reloads when changes are detected. Click **Unwatch** to stop.

## Debug

Launches a customized Chrome Developer Tools window. Supports:
- Breakpoints
- Console
- Source maps
- Element inspection

> **Limitation**: Cannot edit CSS styles in the property inspector.

## Logs

Launches the debugger directly to the JavaScript console — quick access to `console.log` output without the full debugger.

## Package

Packages the plugin as a `.ccx` file for distribution. The package is named after the plugin's ID.

> Get a plugin ID from the [Developer Distribution portal](https://developer.adobe.com/developer-distribution/creative-cloud/docs/guides/plugin_id/) before packaging for public distribution.

## Open Folder

Opens the plugin's source folder in Finder (macOS) or Explorer (Windows).

## Options / Advanced

- **Break on start**: Plugin immediately breaks into the debugger when loaded — useful for tracing initialization.
- **Build folder**: Specify the build output folder relative to `manifest.json`. Required when using React or other bundlers. See [[devtool__working-with-react]].

Click **Save** to persist option changes.

---

## See Also
- [[devtool]]
- [[devtool__working-with-react]]
- [[debugging]]
