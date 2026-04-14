---
title: "Spectrum CSS"
type: guide
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/spectrum-css/"
module: guides
tags: ["uxp_guide", "uxp-misc", "spectrum-css", "Spectrum", "CSS", "theme-awareness"]
summary: "Spectrum CSS 简介：纯 CSS 组件库，无需 JavaScript，提供一致的 UI 风格并自动支持主题感知。建议插件尽量使用 Spectrum 控件以与 Photoshop 原生 UI 保持一致。详细用法见 GitHub 安装文档。"
confidence: high
---

# Spectrum CSS
> If you want to dive right in to using Spectrum CSS, head over to the [GitHub site](https://github.com/adobe/spectrum-css/blob/main/README.md) and read the installation instructions.
Your plugin should use Spectrum-based controls wherever possible in its UI, both for consistency and because, over time, Adobe applications' own controls will migrate to using Spectrum CSS.
Additionally, with Spectrum controls your plugin gets theme awareness essentially for free. So when the user changes from light to dark, you don't have to wire up all those appearance changes yourself.
As used in UXP, Spectrum CSS provides a library of UI components that enable a consistent look and feel, both within an application and for cross-platform and cross-application plugins.
Spectrum CSS is "pure" CSS; no JavaScript or other code is required to use it.
[![Chuck Weger](https://github.com/chuckweger.png)![Valerii Naida](https://github.com/naydav.png)![Barkin Aygun](https://github.com/baaygun.png)Last updated 10/14/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/guides/uxp_guide/uxp-misc/spectrum-css/index.md)