---
title: "photoshopAction"
type: api-reference
module: ps_reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/photoshopaction/"
summary: "photoshopAction 模块提供 Photoshop 动作相关操作。包含 batchPlay/batchPlaySync 执行动作描述符、addNotificationListener/removeNotificationListener 事件监听、recordAction 录制动作、validateReference 验证引用有效性以及 getIDFromString 获取动作 ID。"
tags: ["media", "photoshopAction", "batchPlay", "batchPlaySync", "addNotificationListener", "recordAction", "validateReference", "getIDFromString"]
confidence: high
---

# photoshopAction
The module that facilitates Actions being performed in the UXP-Photoshop world. You may perform your own `batchPlay` commands, or attach listeners using this module.

    const {action} = require('photoshop');
## Functions
### addNotificationListener
23.0
 **async** : _Promise_
Attach a callback function to one or more Photoshop events. The callback has the form `(eventName: string, descriptor: ActionDescriptor) => void`.

    await action.addNotificationListener(['open'], onOpenDocumentHandler);
A [table of events is available](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/eventcodes/#action-events) or the [introspection methods described under `batchPlay`](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/batchplay/) may be employed.
#### Parameters
Name| Type
---|---
`events`
|
 _string_ []
`callback`
|
NotificationListener
### batchPlay
23.0
 _Promise_
Performs a batchPlay call with the provided commands. Equivalent to an `executeAction` in ExtendScript.

    const target = { _ref: 'layer', _enum: 'ordinal', _value: 'targetEnum' };
    const commands = [{ _obj: 'hide', _target: target }];
    await action.batchPlay(commands);
#### Parameters
Name| Type
---|---
`commands`
|
ActionDescriptor[]
`options?`
|
### batchPlaySync
23.1
ActionDescriptor[]
Performs a batchPlay call with the provided commands. Equivalent to an `executeAction` in ExtendScript.

    const target = { _ref: 'layer', _enum: 'ordinal', _value: 'targetEnum' };
    const commands = [{ _obj: 'hide', _target: target }];
    await action.batchPlay(commands);
#### Parameters
Name| Type
---|---
`commands`
|
ActionDescriptor[]
`options?`
|
### getIDFromString
24.0
 _number_
Return the identifier number assigned to an action string value. If the string is not already registered, a new ID will be created and returned.
#### Parameters
Name| Type
---|---
`value`
|
 _string_
### recordAction
25.0
 _Promise_
Records this plugin's action to an active Action recording. See [Action Recording](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/action-recording/) for usage and manifest requirements.

    await action.recordAction({ name: 'My Command', methodName: 'actionHandler'}, {prop: value} );
When the action is invoked, the following top level JavaScript function will be invoked:

    async function actionHandler(executionContext, info) {
        let propValue = info['prop'];
    }
#### Parameters
Name| Type| Description
---|---|---
`options`
|
RecordActionOptions
|
`info`
|
ActionDescriptor
|
Object with action specific information. See [Action Recording](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/action-recording/).
### removeNotificationListener
23.0
 _Promise_
Detaches a listener from a Photoshop event. See [addNotificationListener](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/photoshopaction/#addnotificationlistener)

    await action.removeNotificationListener(['open'], onOpenNewDocument);
#### Parameters
Name| Type
---|---
`events`
|
 _string_ []
`listener`
|
NotificationListener
### validateReference
23.1
 _boolean_
Synchronously validates the given action reference, returning true if it still exists. For example, calling this with a closed document would return false.
This feature is intended for advanced developers who understand well how batchPlay works. Validate reference could get handy when you want to add new DOM functionality or use low-level code for performance optimization.
See [Action references](https://developer.adobe.com/photoshop/uxp/2022/ps_reference/media/batchplay/#action-references) for details.
Supported reference classes: `action`, `document`, `channel`, `layer`, `guide`, `historyState`, `compsClass`, `path`, `actionSet`
#### Parameters
Name| Type
---|---
`ref`
|
ActionReference | ActionReference[]
[![Barkin Aygun](https://github.com/baaygun.png)Last updated 2/8/2022](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/media/photoshopaction.md)
