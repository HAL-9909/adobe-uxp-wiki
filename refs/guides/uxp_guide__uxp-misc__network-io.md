---
title: "Network I/O"
type: guide
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/network-io/"
module: guides
tags: ["uxp_guide", "uxp-misc", "network-io", "fetch", "WebSocket", "XHR", "network"]
summary: "UXP 支持 fetch、XHR、WebSocket 三种网络方式，其中 fetch 最易用。注意：manifest v5 需要在 requiredPermissions.network.domains 中声明访问的域名。"
confidence: high
---

# Network I/O
Many plugin scenarios require use of the network to fetch or push data, to browse remote resources, and to synchronize content, among other reasons. XD implements a robust network stack.
UXP supports `fetch`, `XHR` (XML HTTP Request), and `WebSockets`. Of these, the easiest to use is `fetch`.
[![Chuck Weger](https://github.com/chuckweger.png)![Valerii Naida](https://github.com/naydav.png)![Barkin Aygun](https://github.com/baaygun.png)Last updated 10/14/2021](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/guides/uxp_guide/uxp-misc/network-io/index.md)