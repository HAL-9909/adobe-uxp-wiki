---
title: "Design - Designing for Photoshop"
type: guide
module: design
source: "https://developer.adobe.com/photoshop/uxp/2022/design/ux-patterns/Designingforphotoshop/"
summary: "Photoshop 插件设计详细规范：Panel（非阻塞）和 Dialog（阻塞）界面的尺寸规格、Plugin Launch Pad 展示要求、四种主题适配指南、图标设计规范（单色、主题对比度、按钮状态）、最佳实践（最大宽度、嵌入对象、上下文操作）。"
tags: ["design", "ux-patterns", "panel", "dialog", "themes", "icons", "best-practices"]
confidence: high
---

# Design - Designing for Photoshop
This section will cover the different interfaces in Photoshop available to plugins. This includes specs, guidance around when and how to use the different interfaces and high level UX patterns that exist in Photoshop.
  * Overview
  * Plugins Panel (non-blocking UI)
  * Plugins Dialog (blocking UI)
  * Themes and Icons
  * UX Best Practices

## Overview
There are two interfaces available to plugins in Photoshop: blocking UI (Dialog UI) and non-blocking UI (Panel UI). The Plugin Launch Pad in Photoshop will let users view the list of their installed plugins and open a plugin right from their workspace.
![Photoshop Plugin interfaces](https://developer.adobe.com/photoshop/uxp/2022/static/da7bce95b68b134331502cd32819cc75/bbbf7/pluginsinphotoshop.png)
## Plugins Panel (non-blocking UI)
This section has recommendations when using a Plugins Panel - Non-Blocking UI in Photoshop. If the user needs to have access to the canvas, the plugin panel is the best option, since it’s contextual to the user’s selection and allows the user to modify items on their canvas while interacting with the plugin.
![Photoshop Plugin interfaces](https://developer.adobe.com/photoshop/uxp/2022/static/35a8f6acdc97192247123d8fb7772dc0/bbbf7/Photoshop_panel.png)
**Panel UI - Specs**
MacOS example
![Photoshop Plugin Panel Specs](https://developer.adobe.com/photoshop/uxp/2022/static/a22db9533a85f6281924b768b0325a8f/bbbf7/photoshoppanelspecs.png)
Example
![Photoshop Plugin Panel Example](https://developer.adobe.com/photoshop/uxp/2022/static/19bf61350157705971c6c235373589a0/bbbf7/pspluginexample.png)
**Plugin Launch Pad**
In the Plugin Launch Pad your plugin icon and name will be shown in the list of other plugins the user has installed. If the plugin has a submenu with multiple commands then the submenu labels should let users know what the each command does.
![Photoshop Plugin Lauch Pad](https://developer.adobe.com/photoshop/uxp/2022/static/ef26f4c99fcd46cfd90da1099c14b911/bbbf7/pspluginlaunchpad.png)
## Plugins Dialog (blocking UI)
This section has recommendations when using a Plugins Dialog - Blocking UI in Photoshop. This interface is best used when the plugin needs to run an action and the user doesn’t need to modify or change selection of objects on the canvas.
For more guidance on “Dialog” best practices reference [Spectrum guidelines](https://spectrum.adobe.com/page/dialog)
![Plugin Dialog Specs](https://developer.adobe.com/photoshop/uxp/2022/static/4d99bbc94c951e9dfb006db0ceccebc0/bbbf7/plugindialogspecs.png)
**Panel UI - Specs**
Example
![Plugin Dialog example](https://developer.adobe.com/photoshop/uxp/2022/static/05895e53c50d1144436cc29a1d8fe91d/bbbf7/plugindialogexample.png)
## Themes and Icons
Photoshop has different interface themes users can choose from. Ensure your plugin supports the different themes when designing the plugin UI. The [UXP User Interface Spectrum Components](https://developer.adobe.com/photoshop/uxp/2022/design/user-interface/) support themes.
 **Panel UI - Specs**
Lightest and Light Themes
![Photoshop light and lightest themes](https://developer.adobe.com/photoshop/uxp/2022/static/0c4ac735587fd9900d4ccb6e9eaeaa0b/bbbf7/lightThemes.png)
Dark and Darkest Themes
![Photoshop Dark and Darkest themes](https://developer.adobe.com/photoshop/uxp/2022/static/16ae1885152bcd70ba9142e30d10e321/bbbf7/darkThemes.png)
**Photoshop Icon Guidelines**
This icon is shown when plugin is docked/undocked in the Photoshop application frame. There are a few things to consider when designing an icon for a panel plugin in Photoshop; the color of your icon and themes, icon size, padding and background.
![Photoshop Plugin icon example](https://developer.adobe.com/photoshop/uxp/2022/static/156e94c126b0fbd5c00b5d24ae002988/bbbf7/psiconexample.png) ![Photoshop Plugin icon specs](https://developer.adobe.com/photoshop/uxp/2022/static/19a7f11cfea070ee73bb4a753f275d0d/bbbf7/psiconspecs.png)
Since Photoshop uses themes, make sure there is enough contrast in the different Photoshop themes, or include at least light and dark versions of your icon. Here are some examples of monochromatic icons to support light and dark themes. Button states the icon will have a unselected, hover and selected states
![Photoshop Plugin icon guidelines](https://developer.adobe.com/photoshop/uxp/2022/static/dc2de857cedd9c725c719dade3ff323a/bbbf7/psiconguidelines.png) ![Photoshop Plugin icon Do's and Don'ts](https://developer.adobe.com/photoshop/uxp/2022/static/b10afb45779ab23edb3b8edccd6bee65/bbbf7/psicondosdonts.png)
## UX Best Practices
 **Avoid using minimum fixed widths larger than 240px**
Plugin panels in Photoshop can be docked within other panels. Having a fixed width larger than 240 px can create workspace issues for users. Allowing the user to resize the width and height of the plugin panel can create a better user experience for users interacting with your plugin within Photoshop.
![Photoshop large fixed widths Do](https://developer.adobe.com/photoshop/uxp/2022/static/6f33d69684909b2870449253f15067c6/bbbf7/pslargewidtdo.png) ![Photoshop large fixed widths Don't](https://developer.adobe.com/photoshop/uxp/2022/static/58cad0ef877588ba802de6c9c8fc3f57/bbbf7/pslargewidthdont.png)
**Placing image object into document**
It’s preferable to lead users towards a non-destructive path whenever possible. For example, if the plugin is adding a new image layer the recommendation is to place it as an embedded Smart Object. That way, the original pixels are protected and accessible even after the user makes edits to the layer.
![Photoshop placing an object Do](https://developer.adobe.com/photoshop/uxp/2022/static/879cb78dae0b3d3398391b9803487cdd/bbbf7/psplaceobjectdo.png) ![Photoshop placing an object Don't](https://developer.adobe.com/photoshop/uxp/2022/static/13afaebbefc99313e14208c001b53624/bbbf7/psplaceobjectdont.png)
**Contextual Actions and Photoshop Tools**
When the plugin needs a tool to be selected by the user to continue with the plugin workflow, provide contextual feedback on the plugin UI to let the user know or allow the user to open the photoshop tool from the plugin UI. For example if the user needs to change the color, provide them with an action to launch the photoshop Color Picker from the plugin UI.
![Photoshop contextual tool Do](https://developer.adobe.com/photoshop/uxp/2022/static/cadb31241ba0acfad3711e818204b52c/bbbf7/pscontextualtoolsDo.png) ![Photoshop contextual tool Don't](https://developer.adobe.com/photoshop/uxp/2022/static/17f8ce252fa113ec21d395899fccb3e8/bbbf7/pscontextualtoolsDont.png)
[![Kerri Shotts](https://github.com/kerrishotts.png)![Valerii Naida](https://github.com/naydav.png)![dcaiced0](https://github.com/dcaiced0.png)](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/design/ux-patterns/Designingforphotoshop.md)
