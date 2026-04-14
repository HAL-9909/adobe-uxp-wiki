---
title: "Localization and Platforms"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/localization-and-platforms/"
summary: "介绍如何在 UXP 插件中获取宿主应用的 UI 语言环境（locale）和操作系统类型，用于实现多语言支持和跨平台差异化逻辑。"
tags: ["uxp_guide", "uxp-misc", "localization", "platform-detection", "host", "uiLocale", "os", "macOS", "Windows"]
confidence: high
---

# Localization and Platforms

> **摘要**：本页面讲解如何通过 `uxp.host` 获取插件宿主的语言环境、应用名称和版本，以及通过 `os.platform()` 区分 macOS 和 Windows，适用于需要多语言支持或平台差异化处理的插件开发者。

## Localization

Sometimes it's necessary (for localization or other reasons) to find out what a plugin's host environment is. Here's how to do that:

```javascript
const host = require('uxp').host;
const locale = host.uiLocale;
const hostName = host.name;
const hostVersion = host.version;

console.log(`locale: ${locale}  host ${hostName} version ${hostVersion}`);
```

You can use the returned strings in `switch` statements (or other control flow techniques) to alter your plugin's behavior, such as outputting the correct strings in messages and dialogs.

You can also use it to change properties of HTML components in your panels (typically the `innerHTML` or `innerText` property) so they contain the correct language strings.

## OS Identification

Sometimes you need to write different code depending upon whether your plugin is hosted on macOS or Windows. You can find out what app your plugin is hosted in with this method:

```javascript
const hostOS = require('os').platform();
// note that this is a method, not a property.
```

`hostOS` will contain the string `"darwin"` for macOS and `"windows"` for Windows.

---

## See Also

- [[uxp_guide__uxp-misc__manifest-v4]]
- [[uxp_guide__uxp-misc__manifest-v5]]
- [[uxp_guide__uxp-misc__uxp-toolchain]]
