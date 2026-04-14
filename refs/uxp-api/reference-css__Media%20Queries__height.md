---
title: "height"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-css/Media Queries/height/"
summary: "Enables you to restrict a set of CSS rules to match when the size of the plugin's dialog or panel meets your specified criteria."
tags: ["reference-css", "Media Queries", "height", "CSS", "clipboard"]
confidence: high
---

# reference-css › Media Queries › height
Enables you to restrict a set of CSS rules to match when the size of the plugin's dialog or panel meets your specified criteria.
 **See:**
**Example**

    @media (max-height: 700px) {
        .someElement {
            background-color: red;
        }
    }
## Known Issues
  * When a plugin has multiple panels, only the size of the first panel is used for this calculation. As such, media queries based on viewport size do not make much sense when a plugin as two or more panels.

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-css/Media Queries/height.md)
