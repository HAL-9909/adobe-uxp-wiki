---
title: "User Information"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Modules/uxp/User Information/"
summary: "Includes information about the user. Add the below permission in your plugin's manifest.json file to use this API."
tags: ["reference-js", "Modules", "uxp", "User Information", "manifest", "clipboard"]
confidence: high
---

# reference-js › Modules › uxp › User Information
Includes information about the user.
Add the below permission in your plugin's `manifest.json` file to use this API.

    "requiredPermissions": {
      "enableUserInfo": true
    }
 **Since** : v7.3.0
## userId()
 **Read only** Get the GUID of the plugin user
 **Since** : v7.3.0
**Example**

    let userId = require('uxp').userInfo.userId(); // Get the GUID of plugin user
    console.log(userId); // e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
[![Padma Krishnamoorthy](https://github.com/padmkris123.png)Last updated 10/9/2023](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Modules/uxp/User Information/index.md)
