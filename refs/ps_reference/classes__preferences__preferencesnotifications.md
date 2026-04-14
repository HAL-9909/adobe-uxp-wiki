---
title: "PreferencesNotifications"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/classes/preferences/preferencesnotifications/"
summary: "Notification preferences including Quiet Mode and notification display settings"
tags: ["classes", "preferences", "preferencesnotifications"]
confidence: high
---

# PreferencesNotifications
Notification preferences including Quiet Mode and notification display settings
## Properties
Name| Type| Access| Min Version| Description
---|---|---|---|---
quietMode
|
 _boolean_
|
R W
|
26.11
|
Enables or disables Quiet Mode, which limits in-app messages and notifications. When Quiet Mode is enabled, certain notification preferences become read-only and cannot be modified until Quiet Mode is disabled.
showFeatureOnboarding
|
 _boolean_
|
R W
|
26.11
|
If true, feature introduction notifications are shown. Note: This preference will be locked when Quiet Mode is enabled.
showToolTips
|
 _boolean_
|
R W
|
26.11
|
If true, pop-up definitions or descriptions are displayed on mouseover.
showWhatsNew
|
 _boolean_
|
R W
|
26.11
|
If true, "What's New" update notifications are shown. Note: This preference will be locked when Quiet Mode is enabled.
typename
|
 _string_
|
R
|
26.11
|
The class name of the referenced object: _"PreferencesNotifications"_.
useRichToolTips
|
 _boolean_
|
R W
|
26.11
|
If true, enhanced tooltip displays are shown. Note: This preference will be locked when Quiet Mode is enabled.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/classes/preferences/preferencesnotifications.md)
