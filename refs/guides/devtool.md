---
title: "Adobe UXP Developer Tool"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/"
summary: "UXP Developer Tool (UDT) 的概览页，介绍其核心功能：创建插件模板、加载/调试/打包插件。需要管理员权限才能正常运行。"
tags: ["devtool", "UDT", "debugging", "plugin-management", "installation"]
confidence: high
---

# Adobe UXP Developer Tool

> **摘要**：UXP Developer Tool (UDT) 是开发 UXP 插件的核心工具，提供插件创建、加载、调试、打包的完整工作流。**需要管理员/提升权限**才能正常运行。

## Overview

The Adobe UXP Developer Tool allows you to manage plugins that you are developing for Photoshop (and other UXP-powered host applications). This tool makes it easy to:
- Create plugins based on templates
- Load and debug plugins you're building
- Package plugins for distribution

> **IMPORTANT**: The Adobe UXP Developer Tool requires elevated privileges to function correctly. If your administrator does not enable your ability to elevate to Administrator privileges, you'll be unable to use this tool.

## Installation

Install from the Adobe Creative Cloud application. See [[devtool__installation]] for step-by-step instructions.

## Key Features

| Feature | Description |
|---------|-------------|
| Create Plugin | Generate a new plugin from a template (vanilla JS or React) |
| Load / Reload | Load plugin into Photoshop; reload after code changes |
| Watch | Auto-reload plugin when files change |
| Debug | Launch Chrome-based debugger with breakpoints and console |
| Logs | Quick access to `console.log` output |
| Package | Package plugin as `.ccx` for distribution |

---

## See Also
- [[devtool__installation]]
- [[devtool__udt-walkthrough]]
- [[devtool__plugin-management]]
- [[devtool__plugin-workflows]]
