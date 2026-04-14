---
title: "File Access in UXP"
type: guide
module: guides
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/file-access/"
summary: "介绍 UXP 插件访问文件和文件夹的各种方式，包括插件内部存储、临时存储、外部文件（通过 token 机制）以及 SecureStorage 安全存储的使用方法和注意事项。"
tags: ["uxp_guide", "uxp-misc", "file-access", "SecureStorage", "permissions", "filesystem", "token", "plugin-storage"]
confidence: high
---

# File Access in UXP

> **摘要**：本页面讲解 UXP 插件如何访问不同位置的文件和文件夹，重点介绍沙箱限制下的 token 机制以及用于存储敏感信息的 SecureStorage API，适用于需要读写文件或保存凭据的插件开发者。

## Overview

File and folder access is an important part of many plugins. Files and folders can exist in these locations:

- Inside the plugin folder itself.
- In temporary plugin-specific storage.
- External to the plugin, anywhere in the filesystem. Because of sandboxing requirements of recent OS releases, UXP does not allow arbitrary access to any file on the host system. Therefore, these files are accessed by making a request of the user (by showing a file-picker dialog) and obtaining a _token_.
- In a UXP-specific secure store; this is for secure files that contain sensitive information. See _Secure Storage_, below.
- On the network (not covered here; see the Network I/O section.)

> In the near future, UXP will provide a permissions system for persistent tokens so developers won't need user interaction for the same path every session. For now, if you need constant access to a location to write and read files, please use the UXP sanctioned locations for your plugin, accessed by the methods listed in the FileSystemProvider object of UXP.

## Secure Storage

Sometimes a plugin needs to store sensitive information such as external site tokens or passwords. For these cases, UXP offers Secure Storage, protected storage which can be used to store sensitive data per plugin.

SecureStorage takes a key-value pair and encrypts the value before being stored. After encryption, it stores the key and the encrypted value pair. When the value is requested with an associated key, it's retrieved after being decrypted. Please note that _the key is not encrypted_, thus it's not protected by the cryptographic operation.

There are some caveats for using SecureStorage:

1. SecureStorage is not appropriate for sensitive data which should be kept secret from the current user. SecureStorage is protected under the current user's account credentials. This means the encrypted data can be at risk of being decrypted with the current user's privilege.
2. Data in SecureStorage can be lost for various reasons. For an example, the user could uninstall the host application and delete the secure storage. Or, the cryptographic information used by the secure storage could be damaged by the user accidentally. This will result in loss of data without the secure storage being removed.
3. SecureStorage should be regarded as a cache rather than a persistent storage. Data in SecureStorage should be able to be regenerated from plugins after the time of loss.

---

## See Also

- [[uxp_guide__uxp-misc__network-io]]
- [[uxp_guide__uxp-misc__manifest-v5]]
- [[uxp_guide__uxp-misc__manifest-v4]]
