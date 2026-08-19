# 部署与分发（形态 C：标准 bundle）

本目录是**形态 C 标准第三方 bundle**，应作为**独立 git 仓库 / npm 包**分发（不是放在三形态展示仓库的 `bundle/` 子目录里，那样 `dsh plugin add` 找不到根 package.json）。

## 一、目录结构

```
dsh-dir-tree/          ← 仓库根（package.json 在这里）
├── package.json       # dsh.bundle + dsh.client + prepare 构建脚本
├── cordis.patch.yml   # 插入插件行（id: dir-tree → name: dsh-dir-tree）
├── index.js           # Host 半（connection.rpc.handle + node:fs 列目录）
├── client.js          # Client 半源码（浮窗 UI + connection.rpc.call）
├── client.bundle.js   # 构建产物（prepare 生成，勿手改）
└── build.mjs          # prepare 脚本：esbuild 打包 client.js → client.bundle.js
```

## 二、本地构建（测试前必做）

`client.bundle.js` 是构建产物，安装前必须生成：

```bash
cd dsh-dir-tree
npm install        # 装 esbuild（devDependencies）
node build.mjs     # 生成 client.bundle.js
```

## 三、发布到 GitHub（供 git 安装）

1. 把**本目录的内容**建成一个独立 git 仓库：

```bash
git init
git add .
git commit -m "dsh-dir-tree: 浮窗目录树标准 bundle"
git branch -M main
git remote add origin https://github.com/<你的用户名>/dsh-dir-tree.git
git push -u origin main
```

2. 打 topics：`dsh-plugin`、`deepseek-harness`、`dsh`、`cordis`、`directory-tree`

## 四、用户安装

### 0. 安装 DSH CLI（若未安装）

```bash
npm install -g @deepseek-ai/dsh
```

### 1. git 安装

```bash
dsh plugin add github:<你的用户名>/dsh-dir-tree
```

首次会提示在 profile 的 `pnpm-workspace.yaml` 加：

```yaml
allowBuilds:
  dsh-dir-tree: true
```

复制后重新执行 `dsh plugin add`。

### 2. 启动 DSH（web 界面）

```bash
dsh --profile web
```

### npm 安装（可选）

```bash
npm publish          # 作者先构建并发布
# 用户安装
dsh plugin add dsh-dir-tree
```

## 五、验证清单

- [ ] 右下角出现「📁 当前工作区」浮窗
- [ ] 目录正常加载（不卡「加载中」）
- [ ] 点击 `▶` 懒加载展开子目录
- [ ] 拖拽文件/文件夹到对话框填入路径
- [ ] **切换工作区/会话，目录自动跟随**（核心）
- [ ] 点 `−`/`×` 最小化，右下角按钮恢复

## 六、实测验证记录（已跑通）

已端到端跑通（macOS + `dsh plugin add github:...` + 重启后自动加载），确认：

1. `build.mjs` 的 esbuild 打包格式（`window.__ModuleLoader__.load` 包装）被 clientModules 正确识别 ✅
2. client 半 `inject: ['slots','sessions','connection']` 在 bundle 环境可解析 ✅
3. `authority: 'loopback'` 适用于本地部署 ✅

### 踩坑记录（社区用户必读）

1. **`exports` 缺 `./package.json` → client 半静默跳过（本次最大坑）**
   症状：`dsh plugin add` 成功、`--dump-config` 能看到 `dir-tree` 行、页面无报错，但浮窗不出现；`window.__DSH_BOOT__.entries` 里没有 `dsh-dir-tree`。
   根因：client-modules 用 `require.resolve('<pkg>/package.json')` 定位包；`exports` 一旦定义就成为唯一导出边界，未列出的 `./package.json` 解析失败 → `resolveMeta` 返回 null → 静默跳过。
   修复：`exports` 加 `"./package.json": "./package.json"`。

2. **Client 半缺 `import React` → apply 抛错**
   持久化 bundle 里 React 不是全局，必须 `import React from 'react'`（esbuild 配 `external: ['react']` → `require('react')`，由浏览器模块表提供）。

3. **pnpm 可能缓存旧版 git 依赖**：重装后若 bundle 仍是旧的，`dsh plugin --profile <name> remove dsh-dir-tree` + `pnpm store prune` + 重新 `add`。

### 排查速查

- 浮窗不出现 + 页面无报错 → 先看 `window.__DSH_BOOT__.entries` 有没有你的包名；没有 = client 半没进 graph（多半是 `exports` 少了 `./package.json`）。
- 复现定位：`node -e "const {createRequire}=require('module'); const r=createRequire(process.cwd()+'/'); console.log(r.resolve('<pkg>/package.json'))"`。
