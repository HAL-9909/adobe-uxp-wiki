---
title: "manifest.json 结构详解"
type: concept
domain: adobe-uxp
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/uxp_guide/uxp-misc/manifest-v5/"
summary: "manifest.json 是 UXP 插件的核心配置文件，定义插件 ID、版本、入口点、权限和宿主应用要求，v4 和 v5 在 entrypoints 和 permissions 字段上有重要差异。"
related: ["[[uxp-plugin-lifecycle]]", "[[file-system-access]]"]
created: 2026-04-14
updated: 2026-04-14
confidence: high
---

# manifest.json 结构详解

## 完整示例（v5，推荐）

```json
{
  "id": "com.yourcompany.yourplugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "main": "index.html",
  "manifestVersion": 5,

  "host": [
    {
      "app": "PS",
      "minVersion": "23.0.0"
    }
  ],

  "entrypoints": [
    {
      "type": "panel",
      "id": "mainPanel",
      "label": { "default": "My Panel" },
      "minimumSize": { "width": 200, "height": 100 },
      "maximumSize": { "width": 800, "height": 2000 },
      "preferredDockedSize": { "width": 300, "height": 400 },
      "icons": [
        { "width": 23, "height": 23, "path": "icons/dark.png", "scale": [1, 2], "theme": ["darkest", "dark", "medium"] },
        { "width": 23, "height": 23, "path": "icons/light.png", "scale": [1, 2], "theme": ["lightest", "light"] }
      ]
    },
    {
      "type": "command",
      "id": "runScript",
      "label": { "default": "Run Script" },
      "shortcut": { "mac": "Ctrl+Alt+P", "win": "Ctrl+Alt+P" }
    }
  ],

  "icons": [
    { "width": 48, "height": 48, "path": "icons/plugin-icon.png", "scale": [1, 2] }
  ],

  "requiredPermissions": {
    "localFileSystem": "request",
    "network": {
      "domains": ["https://api.example.com", "https://*.adobe.com"]
    },
    "clipboard": "readAndWrite",
    "ipc": {
      "enablePluginCommunication": true
    }
  }
}
```

## 字段详解

### 顶层必填字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 插件唯一标识，推荐反向域名格式 `com.company.plugin` |
| `name` | string | 插件显示名称 |
| `version` | string | 语义化版本号 `major.minor.patch` |
| `main` | string | 入口 HTML 文件路径，相对于插件根目录 |
| `manifestVersion` | number | 4 或 5，推荐用 5 |
| `host` | array | 支持的宿主应用列表 |

### host 字段

```json
"host": [
  { "app": "PS", "minVersion": "23.0.0" },
  { "app": "ID", "minVersion": "18.0.0" }
]
```

| app 值 | 应用 |
|--------|------|
| `PS` | Adobe Photoshop |
| `ID` | Adobe InDesign |
| `AI` | Adobe Illustrator |
| `XD` | Adobe XD |

### entrypoints 类型

**panel（面板）**：持久显示的 UI 面板
```json
{
  "type": "panel",
  "id": "myPanel",
  "label": { "default": "面板名称", "zh": "中文名称" },
  "minimumSize": { "width": 200, "height": 100 },
  "maximumSize": { "width": 1000, "height": 3000 }
}
```

**command（命令）**：菜单项，点击执行一次性操作
```json
{
  "type": "command",
  "id": "myCommand",
  "label": { "default": "执行命令" },
  "shortcut": { "mac": "Ctrl+Shift+P", "win": "Ctrl+Shift+P" }
}
```

### requiredPermissions（v5 新增）

**文件系统权限**：
```json
"localFileSystem": "request"   // 运行时请求用户授权（推荐）
"localFileSystem": "plugin"    // 只能访问插件自身目录
"localFileSystem": "fullAccess" // 完全访问（需要 Adobe 审核）
```

**网络权限**：
```json
"network": {
  "domains": [
    "https://api.example.com",    // 精确域名
    "https://*.adobe.com",        // 通配符子域名
    "wss://ws.example.com"        // WebSocket
  ]
}
```

**剪贴板权限**：
```json
"clipboard": "readAndWrite"  // 读写剪贴板
"clipboard": "read"          // 只读
```

## v4 vs v5 差异

| 特性 | v4 | v5 |
|------|----|----|
| 权限字段 | `permissions` | `requiredPermissions` |
| 网络访问 | 默认允许所有 | 必须显式声明域名 |
| 文件访问 | `enableUserFolder` | `localFileSystem: "request"` |
| 推荐程度 | 旧版，仍支持 | 推荐使用 |

## 常见错误

### 插件不显示在 PS 菜单中
- 检查 `id` 是否与已安装插件冲突
- 检查 `host.app` 和 `host.minVersion` 是否匹配当前 PS 版本
- 检查 `manifestVersion` 是否正确

### 网络请求被拒绝
- v5 中必须在 `requiredPermissions.network.domains` 中声明目标域名
- 通配符只支持子域名（`*.example.com`），不支持路径通配符

### 图标不显示
- 图标路径相对于插件根目录
- 需要提供 1x 和 2x 两种分辨率
- 支持 PNG 格式，建议 23×23px（1x）和 46×46px（2x）

### 快捷键不生效
- 快捷键可能与 PS 内置快捷键冲突
- mac 和 win 需要分别指定

## 参考

- [[uxp-plugin-lifecycle]] — 插件加载流程
- refs: `guides/uxp_guide__uxp-misc__manifest-v5.md`
- refs: `guides/uxp_guide__uxp-misc__manifest-v4.md`
