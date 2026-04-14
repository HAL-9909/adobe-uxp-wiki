---
title: "UXP 插件生命周期"
type: concept
domain: adobe-uxp
source: "https://developer.adobe.com/photoshop/uxp/2022/guides/getting-started/creating-your-first-plugin/"
summary: "UXP 插件从 manifest.json 加载到 index.html 渲染，panel 和 command 有不同的生命周期，理解生命周期是正确初始化插件、避免内存泄漏的基础。"
related: ["[[manifest-structure]]", "[[executeAsModal-pattern]]"]
created: 2026-04-14
updated: 2026-04-14
confidence: high
---

# UXP 插件生命周期

## 加载流程

```
PS 启动
  └─ 扫描插件目录（~/Documents/Adobe/UXP/Plugins/）
       └─ 读取 manifest.json
            └─ 验证 host.app 和 host.minVersion
                 └─ 注册 entrypoints（panel/command）
                      └─ 用户打开面板 / 执行命令
                           └─ 加载 main（index.html）
                                └─ 执行 <script src="index.js">
                                     └─ 插件初始化完成
```

## Panel 生命周期

面板（panel）是持久存在的 UI 容器，生命周期与 PS 会话绑定。

```js
// index.js
const { entrypoints } = require("uxp");

entrypoints.setup({
  panels: {
    mainPanel: {
      // 面板首次显示时调用
      show(rootNode) {
        console.log("面板显示", rootNode);
        // rootNode 是面板的根 DOM 节点
        // 在这里初始化 UI
      },

      // 面板隐藏时调用（不是销毁，只是不可见）
      hide(rootNode) {
        console.log("面板隐藏");
        // 可以在这里暂停不必要的操作
      },

      // 面板销毁时调用（PS 关闭或插件卸载）
      destroy(rootNode) {
        console.log("面板销毁");
        // 清理事件监听器、定时器等
      },

      // 面板菜单项点击
      invokeMenu(id) {
        if (id === "myMenuItem") {
          // 处理菜单点击
        }
      }
    }
  }
});
```

**注意**：`show` 在面板每次变为可见时都会调用，不只是第一次。如果初始化操作只需执行一次，用标志位控制：

```js
let initialized = false;

entrypoints.setup({
  panels: {
    mainPanel: {
      show(rootNode) {
        if (!initialized) {
          initializeUI(rootNode);
          initialized = true;
        }
      }
    }
  }
});
```

## Command 生命周期

命令（command）是一次性执行的操作，没有持久 UI。

```js
entrypoints.setup({
  commands: {
    runScript: {
      // 用户点击菜单项或触发快捷键时调用
      run() {
        return new Promise(async (resolve, reject) => {
          try {
            await app.activeDocument.executeAsModal(async () => {
              // 执行操作
            }, { commandName: "运行脚本" });
            resolve();
          } catch (e) {
            reject(e);
          }
        });
      }
    }
  }
});
```

## 插件初始化时机

**推荐模式**：在 `show` 回调中初始化，而不是在模块顶层。

```js
// ❌ 不推荐：模块顶层初始化
const app = require("photoshop").app;
const doc = app.activeDocument; // 此时可能没有打开的文档！

// ✅ 推荐：在 show 回调中初始化
entrypoints.setup({
  panels: {
    mainPanel: {
      show() {
        const app = require("photoshop").app;
        if (app.documents.length === 0) {
          showNoDocumentMessage();
          return;
        }
        initializeWithDocument(app.activeDocument);
      }
    }
  }
});
```

## 热重载（UDT Watch 模式）

开发时使用 UXP Developer Tool 的 Watch 功能，文件变化时自动重载插件：

1. 在 UDT 中找到你的插件
2. 点击 `···` → Watch
3. 修改任何文件后，插件自动重载

**注意**：
- 修改 `manifest.json` 需要完整的 Unload → Load，Watch 不够
- 重载时 `destroy` 会被调用，`show` 会重新触发
- 全局变量会被重置，不要依赖全局状态跨重载保持

## 插件目录结构

```
my-plugin/
├── manifest.json      ← 必须
├── index.html         ← 入口（main 字段指向的文件）
├── index.js           ← 主逻辑
├── icons/
│   ├── dark.png       ← 深色主题图标
│   └── light.png      ← 浅色主题图标
└── assets/            ← 其他资源
```

## 插件安装位置

| 平台 | 路径 |
|------|------|
| macOS | `~/Library/Application Support/Adobe/UXP/Plugins/` |
| Windows | `%APPDATA%\Adobe\UXP\Plugins\` |

开发时通过 UDT 加载，不需要手动复制到安装目录。发布时打包为 `.ccx` 文件。

## 参考

- [[manifest-structure]] — manifest.json 字段详解
- [[executeAsModal-pattern]] — 操作文档的正确方式
- refs: `guides/getting-started__creating-your-first-plugin.md`
- refs: `guides/devtool__udt-walkthrough.md`
