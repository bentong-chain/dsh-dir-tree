# dsh-dir-tree

> DeepSeek Harness (DSH) 浮窗**工作区目录树**插件：拖拽文件/文件夹路径到对话框、懒加载、搜索、文件类型图标，切换工作区/会话自动跟随。

A floating workspace **directory-tree** plugin for DeepSeek Harness (DSH): drag-and-drop paths, lazy loading, search, file-type icons, and auto-follow on workspace/session switch.

## 功能 Features

- 📁 浮窗展示当前会话工作区目录树，右下角可最小化
- 🌲 懒加载：点击 `▶` 展开子目录，大目录不卡顿
- 🖱️ 拖拽文件/文件夹到对话框，自动填入完整路径
- 📋 双击复制路径；单击选中
- 🔍 搜索过滤文件名
- 🎨 文件类型图标 + 目录 📁/📂 蓝色高亮 + 缩进树形线
- 🔄 切换工作区/会话，目录树自动跟随
- 🪟 可拖动浮窗位置

## 安装 Install

这是 DSH 的**标准 bundle**，用 `dsh plugin add` 安装，无需源码 checkout、无需改内置包、无需创造模式。

### 0. 安装 DSH CLI（若未安装）

```bash
npm install -g @deepseek-ai/dsh
```

### 1. 安装插件

```bash
dsh plugin add github:bentong-chain/dsh-dir-tree
```

首次会提示在 profile 的 `pnpm-workspace.yaml` 加构建授权：

```yaml
allowBuilds:
  dsh-dir-tree: true
```

复制后重新执行 `dsh plugin add`。

### 2. 启动 DSH（web 界面）

```bash
dsh --profile web
```

> 也可发布到 npm 后用 `dsh plugin add dsh-dir-tree` 安装。

## 使用 Usage

1. 启动 DSH（`dsh --profile web`）后，右下角出现「📁 当前工作区」浮窗
2. 点击文件夹 `▶` 展开子目录
3. 拖拽文件/文件夹到对话框输入框，填入完整路径
4. 双击复制路径；搜索框过滤；点 `−`/`×` 最小化，右下角按钮恢复

## 目录结构 Structure

```
dsh-dir-tree/
├── package.json       # dsh.bundle + dsh.client + prepare 构建脚本
├── cordis.patch.yml   # 插入插件行
├── index.js           # Host 半（connection.rpc.handle + node:fs 列目录）
├── client.js          # Client 半源码（浮窗 UI + connection.rpc.call）
├── client.bundle.js   # 构建产物（prepare 生成，不提交）
└── build.mjs          # prepare 脚本：esbuild 打包 client.js
```

## 技术要点 Technical Notes

- **RPC**：用 `ctx.connection.rpc`（第三方可用的 Client→Host 通道），不依赖 api-remotes、不依赖 Typert 代码生成。
- **工作区跟随**：Client 半从 `ctx.sessions` 拿当前会话 `cwd` 传给 Host；切换工作区/会话时响应式刷新。
- **目录判断**：Host 用 `node:fs` 的 `readdir({ withFileTypes: true })` 直接拿 `Dirent.isDirectory()`，不做逐条 `stat`，大目录不卡。
- **⚠️ `exports` 必须导出 `./package.json`**：client-modules 用 `require.resolve('<pkg>/package.json')` 定位包；只要定义了 `exports` 字段，未列出的子路径就解析失败，client 半会被**静默跳过**（不报错、不进 `window.__DSH_BOOT__`）。务必带上 `"./package.json": "./package.json"`。
- **⚠️ Client 半必须 `import React from 'react'`**：持久化 client bundle 里 React 不是全局变量，要靠 `require('react')` 从浏览器模块表取（`react` 是平台模块之一）；直接引用全局 `React` 会在 apply 时 `ReferenceError`。

## License

MIT
