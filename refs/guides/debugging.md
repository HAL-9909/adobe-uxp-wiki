---
title: "Debugging UXP Plugins"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/debugging/"
summary: "介绍调试 UXP 插件的两种方式：UXP Developer Tool 内置调试器（推荐）和 Chrome DevTools 远程调试，并列出常见问题（manifest 错误、JS 报错、CSS 问题）的排查思路。"
tags: ["debugging", "devtool", "Chrome DevTools", "manifest", "CSS", "console"]
confidence: high
---

# Debugging UXP Plugins

> **摘要**：调试 UXP 插件的完整指南。首选 UXP Developer Tool 的 Debug 功能，也可通过 `chrome://inspect` 使用完整的 Chrome DevTools。涵盖 manifest 错误、JS 异常、CSS 问题的常见排查方法。

## Debugging Tools

There are two ways to debug:

**Option 1 — UXP Developer Tool（推荐）**：After loading a plugin in the Developer Tool, choose `Debug` from the **•••** Actions menu. Supports breakpoints, console, source maps.

**Option 2 — Chrome DevTools**：If you've loaded your plugin using command-line tools, navigate to `chrome://inspect` in Chrome. Press **Configure...** next to "Discover network targets" and add `localhost:xxxx` (the port declared in your `debug.json`).

> **Tip**：Check `Pause on caught exceptions` in the Chrome debugger (Sources tab → right side) to catch all errors.

The UXP Developer Tool's **Watch** feature automatically reloads your plugin whenever JS, HTML, or CSS files change — very useful during active development.

## Common Problems

### Manifest Problems

The smallest glitch in `manifest.json` (misplaced bracket, missing comma) can prevent the plugin from loading. Use a JSON linter (VS Code has one built in). If you see nothing in Photoshop, check the Developer Tool for error messages and inspect `manifest.json` carefully.

### Installation Problems

The only approved way to load a development plugin into Photoshop is via the [UXP Developer Tool](https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/).

### JavaScript Problems

JS errors appear in the debugger console, usually with the offending line number at the top right of the stack trace.

### CSS Problems

UXP supports common HTML/CSS use cases but not all. To debug CSS:
- Use the Debug window's **Elements** panel to inspect the HTML structure
- Select an element to see applied CSS under **Styles** on the right
- Comment out CSS definitions selectively until you see something change

> **Note**：The UXP Developer Tool CSS view does not allow editing styles on the fly, unlike browser DevTools.

### Not Watching

Unless you enable **Watch** from the Actions menu, changes to your files won't reload the plugin automatically. You can always reload manually via **Reload**.

### Gremlins

Sometimes restarting both Photoshop and the UXP Developer Tool resolves mysterious issues.

---

## See Also
- [[devtool]]
- [[devtool__plugin-workflows]]
- [[devtool__udt-walkthrough]]
