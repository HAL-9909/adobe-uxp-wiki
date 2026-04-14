---
title: "Code Samples"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/code_samples/"
summary: "官方示例代码汇总，涵盖主题适配、入口点配置、UI 框架（React/Vue/Svelte）、文件系统、安全存储、网络请求、OAuth、WebAssembly 等常见场景，每个示例均附 GitHub 链接。"
tags: ["samples", "entrypoints", "React", "Vue", "Svelte", "fetch", "WebSocket", "OAuth"]
confidence: high
---

# Code Samples

> **摘要**：官方 GitHub 示例仓库的导航页，列出了覆盖各类常见开发场景的 starter 项目，是快速上手特定功能的最佳起点。所有示例均可在 [uxp-photoshop-plugin-samples](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples) 克隆或下载。

## Theme Awareness

Photoshop provides light and dark themes. Using Spectrum UXP, you can access the Photoshop colors to make your UI look as native as possible.

```css
body {
  background-color: var(--uxp-host-background-color);
  color: var(--uxp-host-text-color);
  border-color: var(--uxp-host-border-color);
  font-size: var(--uxp-host-font-size);
}
```

See [[theme-awareness]] for more details.

## Entrypoints

### Menu Items

If your plugin is meant to automate a simple workflow, or you don't need to collect user input, you can expose commands as entry points in your manifest. These kind of plugins will run headless. A "command" type of entry point will define which global scope method in your plugin's JS file should be called when user clicks the menu item.

```json
"entrypoints": [
  {
    "type": "command",
    "id": "writelayers",
    "label": { "default": "Export Top Layers..." }
  }
]
```

```js
async function writelayers() {
  // Called by Photoshop when user clicks "Plugins > <Your Plugin> > Export Top Layers..."
}
```

See [direct-action-js-sample](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/direct-action-js-sample) for an example.

### Panels

Plugins can present panels that look and feel like the built-in panels in Photoshop. Defining a "panel" type entrypoint will:
- Add a menu item for your plugin with the name defined in the `label` field
- When menu item is clicked, load the `main` field in manifest for the contents of the panel

See [vanilla-js-sample](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/vanilla-js-sample) as an example project.

```json
"entrypoints": [
  {
    "type": "panel",
    "id": "vanilla",
    "label": { "default": "Vanilla JS Sample" }
  }
]
```

For all details, see [[uxp_guide__uxp-misc__manifest-v4]].

## UI Libraries

### React
[React.js](https://reactjs.org/) is one of the most used UI libraries. See [ui-react-starter](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/ui-react-starter).

### Vue
[Vue.js](https://vuejs.org/) is another declarative UI library. See [ui-vue-starter](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/ui-vue-starter).

### Svelte
[Svelte](https://svelte.dev/) compiles your code to a simple JS application. See [ui-svelte-starter](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/ui-svelte-starter).

## UXP Core APIs

### File System Access

Plugins have access only to their own plugin folder, a data folder, and a temporary folder. All other file locations require explicit user permission. See [jszip-sample](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/jszip-sample).

### Secure Storage

Store data across sessions. All APIs are asynchronous.

```js
const secureStorage = require("uxp").storage.secureStorage;
const value = await secureStorage.getItem("key");
```

See [secure-storage-sample](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/secure-storage-sample).

### Web Requests

UXP provides `fetch` globally, matching the HTML DOM `fetch` method. See [web-service-call-js-sample](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/web-service-call-js-sample).

## OAuth Workflows

Connect to any OAuth-supporting service. See [oauth-workflow-sample](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/oauth-workflow-sample).

## Cross Compatible JavaScript

Use `require("uxp").host` to get the current host application name and write plugins that work across multiple Adobe products. See [cross-compatible-js-sample](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/cross-compatible-js-sample).

## External Processes

UXP does not support external objects like ExtendScript, but you can use WebSockets to communicate with other applications. See [desktop-helper-sample](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/desktop-helper-sample) and [io-websocket-sample](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/io-websocket-sample).

UXP also supports WebAssembly. See [wasm-rust-sample](https://github.com/AdobeDocs/uxp-photoshop-plugin-samples/tree/main/wasm-rust-sample).

---

## See Also
- [[getting-started__creating-your-first-plugin]]
- [[uxp_guide__uxp-misc__manifest-v4]]
- [[theme-awareness]]
