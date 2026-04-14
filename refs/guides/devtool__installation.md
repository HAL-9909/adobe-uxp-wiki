---
title: "UXP Developer Tool — Installation"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/devtool/installation/"
summary: "通过 Adobe Creative Cloud 安装 UXP Developer Tool 的步骤，以及首次启动时开启 Developer Mode 的方法（含手动配置方式）。"
tags: ["devtool", "installation", "developer-mode", "Creative Cloud", "permissions"]
confidence: high
---

# UXP Developer Tool — Installation

> **摘要**：从 Creative Cloud 安装 UXP Developer Tool，首次启动需开启 Developer Mode（需要管理员权限）。如果无法通过 UI 开启，可手动创建 `settings.json` 文件。

## Install via Creative Cloud

1. Launch Adobe Creative Cloud. If not installed, [download Creative Cloud](https://creativecloud.adobe.com/apps/download/creative-cloud).
2. Sign in with your Adobe account.
3. Click **All apps** — you should see "UXP Developer Tools" listed.
4. Click **Install** on the UXP Developer Tools card.

Or install directly: [creativecloud.adobe.com/apps/download/uxp-developer-tools](https://creativecloud.adobe.com/apps/download/uxp-developer-tools)

## First Launch — Enable Developer Mode

When you launch the Developer Tool for the first time, you'll be prompted to enable Developer Mode. This is required to load development plugins into Photoshop.

1. Click **Enable** — elevated permissions will be requested.
2. Enter your password or approve the action.

### Manual Configuration (if UI method fails)

Requires Administrative privileges:

1. Quit the UXP Developer Tool.
2. Navigate to:
   - **macOS**: `/Library/Application Support/Adobe/UXP/Developer`
   - **Windows**: `%CommonProgramFiles%/Adobe/UXP/Developer`
   - (Create the folder if it doesn't exist — requires admin rights)
3. Create a file named `settings.json` with:
   ```json
   {"developer": true}
   ```
4. Launch the UXP Developer Tool again.

---

## See Also
- [[devtool]]
- [[devtool__udt-walkthrough]]
- [[devtool__plugin-management]]
