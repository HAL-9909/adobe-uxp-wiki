---
title: "Making your Plugin Theme-aware"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/theme-awareness/"
summary: "通过 CSS 变量（--uxp-host-background-color、--uxp-host-text-color 等）让插件自动适配 Photoshop 的四种主题（Darkest/Dark/Light/Lightest），列出所有可用的主题 CSS 变量及字体大小变量。"
tags: ["theme-awareness", "CSS variables", "CSS", "--uxp-host-background-color", "dark", "light"]
confidence: high
---

# Making your Plugin Theme-aware
## Overview
Photoshop allows the user to switch the UI between four themes:
![Photoshop Theme Colors](https://developer.adobe.com/photoshop/uxp/2022/static/af3b5bda253fd5e5bc711d55453117d4/a3f7c/ps-theme-selection.png)
  * Darkest
  * Dark
  * Light
  * Lightest

If your plugin is not theme aware, it can look out of place (or possibly have unreadable text) when the user switches themes. It's very straightforward to add theme awareness to your plugin, so there's really no reason not to.
## Built-in Theme Colors
The easiest way to make your plugin theme-aware is to make use of a CSS feature called `CSS variables`. CSS variables are just what they sound like: a way to have dynamic property definitions in CSS.
Luckily, Photoshop exposes a number of theme-specific CSS variables that are perfect for making your plugin respond to the user's theme color choice. These variables are:
  * \--uxp-host-background-color
  * \--uxp-host-text-color
  * \--uxp-host-border-color
  * \--uxp-host-link-text-color
  * \--uxp-host-widget-hover-background-color
  * \--uxp-host-widget-hover-text-color
  * \--uxp-host-widget-hover-border-color

And a few more:
  * \--uxp-host-text-color-secondary
  * \--uxp-host-link-hover-text-color
  * \--uxp-host-label-text-color

Finally, there are three dealing with font size:
  * \--uxp-host-font-size
  * \--uxp-host-font-size-smaller
  * \--uxp-host-font-size-larger

## How to Use CSS Variables
In the CSS for your plugin panel, use the built-in CSS variables like this:

    body {
        background-color: var(--uxp-host-background-color);
        color: var(--uxp-host-text-color);
        border-color: var(--uxp-host-border-color);
        font-size: var(--uxp-host-font-size);
    }
Of course, you don't have to style the entire body of your panel with these variables; you could style individual CSS classes instead.

    .bigText {
        color: var(--uxp-host-text-color);
        font-size: var(--uxp-host-font-size-larger);
    }
    .smallText {
        color: var(--uxp-host-text-color);
        font-size: var(--uxp-host-font-size-smaller);
    }
## How Do They Look?
If you create a simple HTML file that includes these CSS variables, here's how they'll look in Photoshop.
On the "darkest" theme, they look like this:
![Darkest Theme](https://developer.adobe.com/photoshop/uxp/2022/static/76fdbbcc4e3a00a43d39ef249ae35030/a4f00/fonts-darkest.png)
And on the "lightest" theme, they look like this:
![Lightest Theme](https://developer.adobe.com/photoshop/uxp/2022/static/de620784d8f852fe019b304c822c90b5/a4f00/fonts-lightest.png)
[![Kerri Shotts](https://github.com/kerrishotts.png)![Chuck Weger](https://github.com/chuckweger.png)![Valerii Naida](https://github.com/naydav.png)![Barkin Aygun](https://github.com/baaygun.png)Last updated 10/14/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/guides/theme-awareness/index.md)
