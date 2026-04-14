---
title: "prompt"
type: api-reference
module: uxp-api
source: "https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global Members/HTML DOM/prompt/"
summary: "Displays a Prompt message dialog putting the application in a modal state while not blocking the Javascript thread and still allowing processing of events in the main event loop."
tags: ["reference-js", "Global Members", "HTML DOM", "prompt", "HTML", "clipboard"]
confidence: high
since: "UXP v7.4"
---

# reference-js › Global Members › HTML DOM › prompt
Displays a Prompt message dialog putting the application in a modal state while **not blocking** the Javascript thread and still allowing processing of events in the main event loop.
UXP behaviour is different from the standard behaviour of blocking the javascript thread of execution until the dialog has been dismissed.
The following are additional simple alerts supported by UXP
  1. [confirm()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/confirm/)
  2. [alert()](https://developer.adobe.com/photoshop/uxp/2022/uxp-api/reference-js/Global%20Members/HTML%20DOM/alert/)

Param| Type| Description
---|---|---
message
|
`string`
|
A string of text to display to the user.
prompt
|
`string`
|
Default value for the field.
 **Example**

    // Below prompt function has 2 params
    // "Enter your name: " - Message to display
    // "Adobe" - Default value that will be present in the Prompt pop-up at launch
    prompt("Enter your name: ","Adobe");
 **Note:** 1\. Since UXP v7.4, `prompt()` can only be invoked in `plugin` via the featureFlags `enableAlerts`. Update your Manifest v5 with the following

    "featureFlags": {
         "enableAlerts": true
     }
  2. Since UXP v7.4, `prompt()` is disabled for `scripts`

[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/uxp-api/reference-js/Global Members/HTML DOM/prompt.md)
