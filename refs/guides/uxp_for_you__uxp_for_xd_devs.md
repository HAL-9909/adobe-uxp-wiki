---
title: "UXP for XD Developers"
type: guide
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_for_you/uxp_for_xd_devs/"
module: guides
tags: ["uxp_for_you", "uxp_for_xd_devs", "batchPlay", "manifest", "migration"]
summary: "XD 开发者迁移到 Photoshop UXP 的注意事项：manifest 版本差异（XD v3.x vs PS v4.x，XD v35+ 已统一）、PS API 比 XD 更复杂但仍在快速完善、可用 batchPlay 访问尚未暴露的 API。"
confidence: high
---

# UXP for XD Developers
As of this writing, the only other Creative Cloud application that supports UXP is [Adobe XD](https://developer.adobe.com/xd/uxp/). Here are the main differences between UXP in Photoshop and UXP in XD.
## Manifest JSON
The manifest.json file used in XD plugins before version 34 is version 3.x, which differs from the manifests used in Photoshop UXP (version 4.x and later) in a number of ways. In XD versions 35 and later, the manifest versions are the same.
So if you have an XD plugin that you are porting to Photoshop, make sure to look at the current structure of the [manifest.json](https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/manifest-v4/) file.
## Host Application API
Obviously Photoshop and XD are very different applications and, as such, they expose very different DOMs and APIs. Additionally, Photoshop has a large number of different use cases, each with its own kind of objects and properties; it's a much more complex application than XD.
As of this writing, the [Photoshop API](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/) is less mature than what's available in XD, but this is changing rapidly with each Photoshop release. Until the Photoshop API surface is complete for every object of interest, you can use an interface called [batchPlay](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/batchplay/) to get to objects, properties, and actions that are not yet exposed to UXP directly.
[![Kerri Shotts](https://github.com/kerrishotts.png)![Chuck Weger](https://github.com/chuckweger.png)![Valerii Naida](https://github.com/naydav.png)![Barkin Aygun](https://github.com/baaygun.png)![Padma Krishnamoorthy](https://github.com/padmkris123.png)Last updated 10/19/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/guides/uxp_for_you/uxp_for_xd_devs/index.md)