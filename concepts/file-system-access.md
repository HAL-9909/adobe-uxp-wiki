---
title: "UXP 文件系统访问"
type: concept
domain: adobe-uxp
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/file-access/"
summary: "UXP 通过 localFileSystem API 访问文件，与浏览器 File API 完全不同，需要在 manifest 中声明权限，支持读写本地文件和文件夹，是插件保存配置、导出结果的核心能力。"
related: ["[[manifest-structure]]", "[[uxp-vs-browser]]"]
created: 2026-04-14
updated: 2026-04-14
confidence: high
---

# UXP 文件系统访问

## 权限配置

首先在 manifest.json 中声明文件系统权限：

```json
{
  "requiredPermissions": {
    "localFileSystem": "request"
  }
}
```

| 权限值 | 说明 |
|--------|------|
| `plugin` | 只能访问插件自身目录（默认） |
| `request` | 运行时弹窗请求用户授权（推荐） |
| `fullAccess` | 完全访问，需要 Adobe 审核 |

## 获取文件系统实例

```js
const { localFileSystem: fs } = require("uxp").storage;
```

## 常用操作

### 让用户选择文件（打开）

```js
const file = await fs.getFileForOpening({
  allowMultiple: false,
  types: ["png", "jpg", "jpeg", "psd"]
});

if (file) {
  const content = await file.read({ format: storage.formats.binary });
  console.log("文件大小:", content.byteLength);
}
```

### 让用户选择保存位置

```js
const { storage } = require("uxp");
const { localFileSystem: fs } = storage;

const file = await fs.getFileForSaving("output.png", {
  types: ["png"]
});

if (file) {
  // 写入二进制数据
  await file.write(imageData, { format: storage.formats.binary });
  console.log("保存成功:", file.nativePath);
}
```

### 读写文本文件

```js
// 读取文本
const file = await fs.getFileForOpening({ types: ["json", "txt"] });
const text = await file.read({ format: storage.formats.utf8 });
const config = JSON.parse(text);

// 写入文本
const saveFile = await fs.getFileForSaving("config.json");
await saveFile.write(JSON.stringify(config, null, 2), {
  format: storage.formats.utf8
});
```

### 访问插件自身目录

```js
// 插件目录（只读，存放插件文件）
const pluginFolder = await fs.getPluginFolder();

// 插件数据目录（可读写，存放用户数据/配置）
const dataFolder = await fs.getDataFolder();

// 在数据目录中创建/读取文件
const configFile = await dataFolder.getEntry("config.json");
if (configFile) {
  const text = await configFile.read({ format: storage.formats.utf8 });
  return JSON.parse(text);
}
```

### 选择文件夹

```js
const folder = await fs.getFolder();
if (folder) {
  // 列出文件夹内容
  const entries = await folder.getEntries();
  for (const entry of entries) {
    console.log(entry.name, entry.isFile ? "文件" : "文件夹");
  }
}
```

### 创建文件

```js
const folder = await fs.getFolder();
const newFile = await folder.createFile("output.txt", { overwrite: true });
await newFile.write("Hello UXP!", { format: storage.formats.utf8 });
```

## 实用模式：持久化插件配置

```js
const { localFileSystem: fs, formats } = require("uxp").storage;

async function loadConfig() {
  try {
    const dataFolder = await fs.getDataFolder();
    const entries = await dataFolder.getEntries();
    const configEntry = entries.find(e => e.name === "config.json");
    if (!configEntry) return {};
    const text = await configEntry.read({ format: formats.utf8 });
    return JSON.parse(text);
  } catch (e) {
    return {};
  }
}

async function saveConfig(config) {
  const dataFolder = await fs.getDataFolder();
  const file = await dataFolder.createFile("config.json", { overwrite: true });
  await file.write(JSON.stringify(config, null, 2), { format: formats.utf8 });
}
```

## 与浏览器 File API 的差异

| 特性 | 浏览器 | UXP |
|------|--------|-----|
| 获取文件 | `<input type="file">` | `fs.getFileForOpening()` |
| 读取文件 | `FileReader` | `file.read()` |
| 写入文件 | 不支持直接写入 | `file.write()` |
| 访问路径 | 沙箱，无法获取真实路径 | `file.nativePath` 获取真实路径 |
| 持久化存储 | `localStorage` / `IndexedDB` | `fs.getDataFolder()` |

## 注意事项

- `getFileForOpening` 和 `getFolder` 会弹出系统文件选择器，必须由用户交互触发（不能在插件加载时自动调用）
- `getDataFolder()` 返回的目录在插件卸载时不会自动清除
- 文件路径在 macOS 和 Windows 上格式不同，用 `file.nativePath` 获取平台原生路径
- 大文件读写建议用 binary 格式，避免编码问题

## 参考

- [[manifest-structure]] — localFileSystem 权限配置
- [[uxp-vs-browser]] — UXP 与浏览器 API 差异
- refs: `guides/uxp_guide__uxp-misc__file-access.md`
- refs: `uxp-api/reference-js__Modules__storage.md`
