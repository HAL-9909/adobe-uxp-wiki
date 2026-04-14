---
title: "UXP Hybrid plugin - Distribute"
type: guide
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/hybrid-plugins/distribute/"
module: guides
tags: ["hybrid-plugins", "distribute", "distribution", "packaging", "code-signing", "notarize"]
summary: "Hybrid 插件的发布要求：遵循通用打包指南，同时需要对 macOS 可执行文件进行 Apple Developer ID 代码签名和公证，证书有效期至少一年，并确保支持 Mac M1/Intel/Windows 三种架构。"
confidence: high
---

# UXP Hybrid plugin - Distribute
Prepare your hybrid plugin to be listed in the Creative Cloud Marketplace via [Developer Distribution](https://developer.adobe.com/developer-distribution/creative-cloud/docs/guides/getting_started/) by following the [general packaging guidelines](https://developer.adobe.com/photoshop/uxp/2022/guides/distribution/packaging-your-plugin/).
Additionally, remember to:
  1. Follow the instructions regarding the plugin structure from the SDK’s README
  2. Sign and notarize the executables for macOS with a valid developer certificate from an Apple developer account. Self-signed/test certificates are not allowed.
  3. Make sure the certificate is valid for at least one year.
  4. Ensure the plugin works on all three architectures - Mac M1, Mac Intel, and Windows Intel. Find some tips in this [guide](https://developer.adobe.com/photoshop/uxp/2022/guides/hybrid-plugins/faqs/#how-can-i-prepare-the-binaries).

 **Important note:** Since hybrid plugins have native capabilities, the users will be required to enter their OS admin credentials (as illustrated below) during plugin installation and update.
![Pluign install dialog in macOS](https://developer.adobe.com/photoshop/uxp/2022/static/90c8d4245d5025ce3fa4108d5e6cb037/bbbf7/plugin-install-dialog-mac.png) ![Plugin install dialog in Windows](https://developer.adobe.com/photoshop/uxp/2022/static/819489148da9b2471278b399e641d60b/bbbf7/plugin-install-dialog-win.png)
[![Erin F.](https://github.com/ErinFinnegan.png)![padmkris123](https://github.com/padmkris123.png)Last updated 3/7/2023](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/guides/hybrid-plugins/distribute/index.md)