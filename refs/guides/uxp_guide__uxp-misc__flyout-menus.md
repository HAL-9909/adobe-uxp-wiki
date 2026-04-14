---
title: "Flyout Menus in UXP Photoshop"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/flyout-menus/"
summary: "介绍如何在 UXP Photoshop 插件中定义和处理 flyout 菜单（面板右上角汉堡菜单），通过 entrypoints.setup() 的 menuItems 和 invokeMenu 回调实现菜单交互。"
tags: ["uxp_guide", "uxp-misc", "flyout-menus", "entrypoints", "panel", "menuItems", "invokeMenu"]
confidence: high
---

# Flyout Menus in UXP Photoshop

> **摘要**：本页面讲解如何为 Photoshop UXP 面板添加 flyout 菜单（点击面板右上角汉堡图标弹出），通过 JSON 结构定义菜单项并在 `invokeMenu` 回调中处理用户选择，适用于需要在面板外提供额外操作入口的插件开发者。

A flyout menu in Photoshop is shown when the user clicks on the hamburger icon at the top right of your panel. You can use them to invoke operations that, for one reason or another, you don't want to take up real estate on your panel.

For flexibility, flyout menus are defined by supplying a JSON structure to UXP at runtime, as in the example below.

## Defining Flyout Menus

Flyout menus are defined by a JSON structure that's passed to the UXP `entrypoints.setup` method. The JSON tells UXP what the menuitems are, and what to do when they're invoked. In the following example, there are three starship-related menuitems. When a menuitem is chosen by the user ("invoked"), UXP calls the plugin-defined function `handleFlyout`.

```javascript
const { entrypoints } = require("uxp");
// the setup() function tells UXP how to handle
// the entrypoints defined in your manifest.json file.
entrypoints.setup({
  panels: {
    my_panel_entrypoint: {
      show() {
        // put any initialization code for your plugin here.
      },
      menuItems: [
        {id: "setWarpFactor", label: "Warp Factor 1"},
        {id: "raiseShields", label: "Shields Up"},
        {id: "makeItSo", label: "Engage"}
      ],
      invokeMenu(id) {
        handleFlyout(id);
      }
    }
  }
});
```

## Handling Flyouts

The `handleFlyout` function (defined above) gets passed the flyout menu id. It can use this id to dispatch code to handle each menuitem, as shown below.

```javascript
function handleFlyout(id) {
  switch (id) {
    case "setWarpFactor": {
        console.log("Aye captain");
        break;
    }
    case "raiseShields": {
        console.log("Shields at 40 percent");
        break;
    }
    case "makeItSo": {
        console.log("Warp drive is offline");
        break;
    }
  }
}
```

---

## See Also

- [[uxp_guide__uxp-misc__manifest-v4]]
- [[uxp_guide__uxp-misc__manifest-v5]]
- [[uxp_guide__uxp-misc__plugin-icons]]
