---
title: "alert"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/HTML DOM/alert/"
summary: "Displays an Alert message dialog putting the application in a modal state while not blocking the JavaScript thread and still allowing processing of events in the main event loop."
tags: ["reference-js", "Global Members", "HTML DOM", "alert", "HTML", "JavaScript"]
confidence: high
since: "UXP v7.4"
---

# reference-js › Global Members › HTML DOM › alert
Displays an Alert message dialog putting the application in a modal state while **not blocking** the JavaScript thread and still allowing processing of events in the main event loop.
UXP behaviour is different from the standard behaviour of blocking the JavaScript thread of execution until the dialog has been dismissed.
The following are additional simple alerts supported by UXP
  1. [confirm()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/confirm/)
  2. [prompt()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/prompt/)

Param| Type| Description
---|---|---
message
|
`string`
|
A message you want to display in the alert dialog

 **Example**

    alert("This is alert message");
 **Note:** 1\. Since UXP v7.4, `alert()` can only be invoked in `plugin` via the featureFlags `enableAlerts`. Update your Manifest v5 with the following

    "featureFlags": {
         "enableAlerts": true
     }
  2. Since UXP v7.4, `alert()` is disabled for `scripts`

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/HTML DOM/alert.md)
