---
title: "confirm"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/HTML DOM/confirm/"
summary: "Displays a Confirm message dialog putting the application in a modal state while not blocking the Javascript thread and still allowing processing of events in the main event loop."
tags: ["reference-js", "Global Members", "HTML DOM", "confirm", "HTML", "clipboard"]
confidence: high
since: "UXP v7.4"
---

# reference-js › Global Members › HTML DOM › confirm
Displays a Confirm message dialog putting the application in a modal state while **not blocking** the Javascript thread and still allowing processing of events in the main event loop.
UXP behaviour is different from the standard behaviour of blocking the javascript thread of execution until the dialog has been dismissed.
The following are additional simple alerts supported by UXP
  1. [alert()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/alert/)
  2. [prompt()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/prompt/)

Param| Type| Description
---|---|---
message
|
`string`
|
A string you want to display in the confirmation dialog.
 **Example**

    confirm("This is confirmation message");

    confirm("This is confirmation message");
 **Note:** 1\. Since UXP v7.4, `confirm()` can only be invoked in `plugin` via the featureFlags `enableAlerts`. Update your Manifest v5 with the following

    "featureFlags": {
         "enableAlerts": true
     }

    "featureFlags": {
         "enableAlerts": true
     }
  2. Since UXP v7.4, `confirm()` is disabled for `scripts`

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/HTML DOM/confirm.md)
