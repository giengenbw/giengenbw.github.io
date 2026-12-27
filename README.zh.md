<p align="center">
  <img src="assets/logo.png" alt="z-lab V9" width="128" />
</p>

<h1 align="center">z-lab V9</h1>

<p align="center">内部采购培训与本地订单复核浏览器演示，版本 0.9.0。</p>

## 概述

z-lab V9（`package.json` 中名称为 `z-lab`，版本 `0.9.0`）是一套内部采购流程训练与复核界面。界面语言为德文、英文和中文。本仓库是 GitHub Pages 静态包：React 19 与 Vite 前端、共享动作计划，以及本地沙箱。仓库不含租户、凭据、真实 SAP 数据，也不含网关服务端。

## 快速开始

```bash
npm ci
npm test
npm run dev
npm run build
npm run preview
npm run html
```

`npm run html` 会构建 `dist/`，并在仓库根目录写出 `z-lab_V9_DE_EN_ZH.html`。

完整说明见主 [README.md](README.md)。
