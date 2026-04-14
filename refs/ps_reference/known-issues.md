---
title: "Known Issues and Workarounds"
type: api-reference
source: "https://developer.adobe.com/photoshop/uxp/2022/ps_reference/known-issues/"
module: ps_reference
tags: ["known-issues", "batchPlay", "dialog", "modal", "lockDocumentFocus", "workaround"]
summary: "Photoshop UXP API 已知问题与解决方案。记录了 dialog.showModal 不触发 Photoshop 模态状态的问题（需传入 lockDocumentFocus: true），以及 Photoshop 23.4.1 中 batchPlay move 命令抛出异常增多的变更说明。"
confidence: high
---

# Known Issues and Workarounds
## Dialog modal state
Using a dialog element's [showModal method](https://developer.adobe.com/../reference-js/Global%20Members/HTML%20Elements/HTMLDialogElement/#showmodal) does not put Photoshop into a modal state as expected of a dialog. There is an options parameter available in Photoshop to enable the modal state. Sending the option `lockDocumentFocus: true` will tell Photoshop to lock the UI while the dialog is up.

    document.querySelector("dialog").showModal({lockDocumentFocus: true});
## Photoshop 23.4.1 (July 2022)
### Increased batchPlay throwing
A change was introduced in Photoshop which will cause `batchPlay` calls to throw more often on a bad request. In this update in particular, the `move` command on layers may be more sensitive to the state of your Document, and throw where it previously had not.
We suggest that if you are using `batchPlay` to enhance your plugin, that you guard against such possibilities with an appropriate try-catch block, or use the DOM APIs when applicable.
[](https://github.com/AdobeDocs/uxp-photoshop/commits/main/src/pages/ps_reference/known-issues/index.md)