---
title: "Working with React (and Bundlers) in UDT"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/working-with-react/"
summary: "使用 React、Vue、Webpack、Parcel 等框架/打包工具时，如何正确配置 UXP Developer Tool 的加载路径和 Watch 联动，避免构建步骤与 UDT 重载冲突。"
tags: ["React", "webpack", "bundler", "devtool", "build", "watch", "manifest"]
confidence: high
---

# Working with React (and Bundlers) in UDT

> **摘要**：使用打包工具（React/Webpack/Parcel 等）时，UDT 需要特殊配置才能正确加载和热重载。核心是在 Options → Advanced 中指定 build 输出目录，并让 UDT Watch 与框架的 watch 进程协同工作。

## Two manifest.json Files

When using a bundler, you'll have **two** `manifest.json` files:
- One in your **source** directory
- One in your **distribution/build** directory

### Option A: Load from distribution manifest (simpler but fragile)

Load the plugin using the distribution `manifest.json`. If your build steps delete/recreate the distribution folder, the plugin may not reload correctly.

### Option B: Load from source manifest (recommended)

1. Load the plugin using the **source** `manifest.json`.
2. Open **•••** → **Options** → **Advanced**.
3. Enter the **relative path** from the source `manifest.json` to your build output folder.
4. Click **Save**.

This way, build steps that clean the distribution folder won't break UDT reloading.

> **Note**: Always run `npm install` or `yarn install` before loading a framework-based plugin. UDT will not install dependencies for you.

## Watch with Bundlers

UDT's Watch feature watches for file changes, but it doesn't know about your build steps. To get auto-reload working:

1. Run your framework's **watch** build process in a terminal (e.g. `npm run watch`)
2. Enable **•••** → **Watch** in UDT

When your watch process detects a change and rebuilds, UDT sees the resulting build changes and reloads the plugin in Photoshop.

---

## See Also
- [[devtool__plugin-workflows]]
- [[devtool__plugin-management]]
- [[code_samples]]
