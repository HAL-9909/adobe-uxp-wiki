---
title: "fetch"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/Data Transfers/fetch/"
summary: "Fetches a resource from the network."
tags: ["reference-js", "Global Members", "Data Transfers", "fetch", "manifest", "permissions"]
confidence: high
---

# reference-js › Global Members › Data Transfers › fetch
Fetches a resource from the network.
 **Returns** : `Promise` Promise that resolves to a Response object.
**Throws** :
  * `TypeError` If init.body is set and init.method is either "GET" or "HEAD".
  * `TypeError` If either network error or network time-out occurs after a http request is made.
  * `TypeError` If there is a failure in reading files in FormData during posting FormData.
In order to leverage `fetch`, update the `manifest.json` with the `network.domains` permission shown below. **Example:**

    {
      "permissions": {
          "network": {
              "domains": [
                  "https://www.adobe.com",
                  "https://*.adobeprerelease.com",
                  "wss://*.myplugin.com"
              ]
          }
      }
    }
 **Limitation:** From UXP v7.4.0 onwards `permissions.network.domains` does not support WildCards in top-level domains. **Example:**

    "domains": [ "https://www.adobe.*", "https://www.*" ]
 **See** : [Headers](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Headers/), [Request](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Request/) and [Response](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/Data%20Transfers/Response/)
Param| Type| Description
---|---|---
input
|
`string` | `Request`
|
Either the URL string to connect with or a Request object having the URL and the init option.
[init]
|
`Object`
|
`(Optional)` Custom settings for a HTTP request.
[init.method]
|
`string`
|
HTTP request method. The default value is "GET".
[init.headers]
|
`Headers`
|
HTTP request headers to add.
[init.body]
|
`string` | `ArrayBuffer` | `TypedArray` | `Blob` | `FormData` | `URLSearchParams`
|
Body to add to HTTP request.
[init.credentials]
|
`string`
|
Indicates whether to send cookies. The default value is "include". Possible values and functions are as follows:
  * "omit" : cookies are NOT sent.
  * "include" : cookies are sent.

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/Data Transfers/fetch.md)
