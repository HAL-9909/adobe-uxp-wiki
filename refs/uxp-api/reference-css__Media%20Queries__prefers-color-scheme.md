---
title: "prefers color scheme"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-css/Media Queries/prefers-color-scheme/"
summary: "Enables you to restrict a set of CSS rules to match only when a specific theme is being used by the host application. Value| Ps| Xd"
tags: ["reference-css", "Media Queries", "prefers-color-scheme", "CSS", "clipboard"]
confidence: high
---

# reference-css › Media Queries › prefers-color-scheme
Enables you to restrict a set of CSS rules to match only when a specific theme is being used by the host application.
Value| Ps| Xd
---|---|---
`lightest`
|
✓
|
*
`light`
|
✓
|
–
`medium`
|
–
|
–
`dark`
|
✓
|
–
`darkest`
|
✓
|
–
* XD only supports a single theme. This wll match the "lightest" theme in XD 35.
**Example**

    :root {
        --primary-color: #E8E8E8; /* default colors are for dark themes */
    }
    @media (prefers-color-scheme: lightest), (prefers-color-scheme:light) {
        :root {
            --primary-color: #181818; /* override for light themes */
        }
    }
## Known Issues
  * There are occasionally race conditions when applying colors based on this media query, especially for styles created and then applied dynamically. Generally the only time the colors are guaranteed to be correct are when a plugin is loaded or when a theme change is complete.

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-css/Media Queries/prefers-color-scheme.md)
