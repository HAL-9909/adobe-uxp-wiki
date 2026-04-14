---
title: "Plugin Management in UXP Developer Tool"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/plugin-management/"
summary: "介绍如何在 UXP Developer Tool 中创建新插件（从模板）、添加已有插件（选择 manifest.json）、以及从工作区移除插件（不删除文件）。"
tags: ["devtool", "plugin-management", "manifest", "template", "workspace"]
confidence: high
---

# Plugin Management in UXP Developer Tool

> **摘要**：管理开发工作区中的插件：从模板创建新插件、添加已有插件、清理工作区。移除插件不会删除磁盘上的文件。

## Creating a New Plugin

1. Click **Create Plugin...**
2. Fill in the dialog:

| Field | Notes |
|-------|-------|
| Plugin Name | Any name |
| Plugin Id | Unique ID. For dev use any string; for publishing get one from [Developer Distribution portal](https://developer.adobe.com/developer-distribution/creative-cloud/docs/guides/plugin_id/) |
| Plugin Version | e.g. `1.0.0` |
| Host Application | Select **Adobe Photoshop** |
| Host Application Version | `23.0.0` minimum (earlier versions don't support UXP) |
| Template | `ps-starter` (vanilla JS) or `ps-react-starter` (React) |

3. Click **Select Folder** — plugin files are created **inside** the folder you select (not in a subfolder), so create a new empty folder first.

## Adding an Existing Plugin

1. Click **Add Plugin...** (or **Add Existing Plugin...** if workspace is empty)
2. A file picker appears — select the `manifest.json` in your plugin folder.
3. The plugin is added to your workspace.

## Removing a Plugin

- Check the plugin's checkbox → click **Remove Selected** (upper-right corner).
- **Removing does NOT delete files from disk.** You can re-add the plugin later.

---

## See Also
- [[devtool]]
- [[devtool__plugin-workflows]]
- [[devtool__udt-walkthrough]]
