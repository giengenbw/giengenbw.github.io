<p align="center">
  <img src="assets/logo.png" alt="ZIEGLER LAB V9" width="128" />
</p>

<h1 align="center">ZIEGLER LAB V9</h1>

<p align="center">用于采购谈判训练与本地订单核对的内部浏览器演示程序，版本 0.9.0。</p>

<p align="center">
  <a href="./README.en.md"><img alt="English" src="https://img.shields.io/badge/English-EN-334155?style=for-the-badge" /></a>
  <a href="./README.de.md"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-DE-334155?style=for-the-badge" /></a>
  <a href="./README.zh.md"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-ZH-0F766E?style=for-the-badge" /></a>
</p>

<p align="center">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-React_19-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img alt="version" src="https://img.shields.io/badge/version-0.9.0-0F172A?style=flat-square" />
  <img alt="status" src="https://img.shields.io/badge/status-internal-B45309?style=flat-square" />
</p>

<a id="readme-zh"></a>

## 中文

### 概述

ZIEGLER LAB V9（`package.json` 中名称为 `ziegler-lab`，版本 `0.9.0`）是一套内部采购流程训练与复核界面。界面语言为德文、英文和中文。本仓库是 GitHub Pages 静态包：React 19 与 Vite 前端、共享动作计划，以及本地沙箱。仓库不含租户、凭据、真实 SAP 数据，也不含网关服务端。

### 功能

`src/catalog.js` 中的产品文案定义了六个 Agent：

- 谈判训练 Agent：虚构供应商对话，模式为 Guided / Practice / Assessment，规则型教练提示、人工事件，以及引用对话证据的复盘。未连接真实模型。
- 采购申请 BANF、创建采购订单、订单确认、交期跟踪和发票核对，均作用于本地案例。此处的“创建采购订单”只生成本地草稿。界面本地声明写明：不向 SAP 过账、不发送邮件、不付款、不接入真实模型。
- 从 Agent 中心可加载的演示案例：正常流程、价格与数量差异、延期交付。演示数据标明为虚构。本地引擎要求采购订单号匹配 `4500` 加 6 位数字；这是演示约定，不是通用 SAP 规则。
- SAP / Microsoft 365 工作台（`src/Enterprise.jsx`、`src/enterprise-client.mjs`）。默认使用 `shared/actions.mjs` 中的本地沙箱，返回虚构订单、邮件和文件。客户端也可以调用另行部署的 HTTP(S) 网关，访问 `/api/v1/capabilities`、采购订单、Graph 邮件与文件，以及动作预览、批准和执行。`file://` 页面拒绝连接真实网关。本仓库不包含该网关：没有 `server/` 目录，`package.json` 也没有网关脚本。
- 共享动作：`sap.createRequisition`、`sap.createPurchaseOrder`、`graph.createDraft`。在沙箱中这些动作不写入 SAP，也不发送邮件。界面文案写明本版本不发送邮件、不做发票过账、不付款。

### 目录结构

- `src/` — 界面、文案目录、采购引擎、企业客户端。
- `shared/actions.mjs` — 动作校验与浏览器内沙箱计划器。
- `tests/engine.test.mjs`、`tests/actions.test.mjs` — 由 `npm test` 运行。
- `scripts/pack-html.mjs` — 将生产构建打包为单个 HTML 文件。
- `index.html` — Vite 开发入口，不是预构建站点。
- `dist/` — `npm run build` 的输出。GitHub Actions 只发布该目录。
- `site/` — 预构建静态副本，用于不经构建直接发布。
- `.github/workflows/pages.yml` — 执行 `npm ci`、`npm test`、`npm run build`，并部署 `dist/`。
- `docs/` — `INTEGRATION.md`、`openapi.json`、`TEST_REPORT.md`、`PRODUCTION_CHECKLIST.md`、`CHANGELOG.md`，以及一份浏览器报告 JSON。
- `DISTRIBUTION.md`、`THIRD_PARTY_NOTICES.txt`、`SHA256_MANIFEST.json`。

### 运行环境

- 开发和重新构建需要 Node.js `^20.19.0 || >=22.12.0` 以及 npm，以 `package.json` 的 `engines` 为准。
- 依赖：`react`、`react-dom`。开发依赖：`vite`。
- `npm ci` 需要网络。仓库不包含 `node_modules`。
- 单文件 HTML 只需启用 JavaScript 的浏览器，不需要 Node.js。

### 快速开始

```bash
npm ci
npm test
npm run dev
npm run build
npm run preview
npm run html
```

`npm run dev` 与 `npm run preview` 绑定主机 `127.0.0.1`。`npm run html` 会构建 `dist/`，并在仓库根目录写出 `ZIEGLER_LAB_V9_DE_EN_ZH.html`。`vite.config.js` 将 `base` 设为 `./`，构建后的资源使用相对路径。

GitHub Pages 以 `.github/workflows/pages.yml` 为准：推送到 `main`，或手动运行工作流；Pages 来源选择 GitHub Actions，并确认只发布 `dist/`。不要单独发布开发用的 `index.html`。若不构建，可将 `site/` 的内容放到发布仓库根目录。Pages 站点可能公开。不要把真实订单、个人数据或密钥放到该站点。

### 说明

- 所有演示记录均应视为虚构。把企业订单复制为本地案例时会清除审核标记；若启用了浏览器记忆，该案例可能被保存。
- 按界面文案，本地案例导入接受不超过 2 MB 的 JSON、最多 100 个案例，并且会替换本地案例列表。交期编辑在 500 条收货时停止继续添加。沙箱计划器的计划有效期为五分钟（`ttlMs` 为 300000），内存中最多 300 个计划、500 条事件。幂等只存在于该进程内存。
- 企业工作台文案写明最多列出 20 条，且不会自动全量同步。沙箱返回的是固定虚构数据，不是对邮箱或 SAP 的实时查询。
- 侧栏折叠：`Alt+[` 为左栏，`Alt+]` 为右栏。折叠不会清空训练会话。
- `docs/INTEGRATION.md` 描述的网关配置并未在本仓库实现。仅当 IT 另行提供网关时再参照该文档。不要提交令牌或 `.env`。
- 本仓库没有 `LICENSE` 文件。
- 三语合订本是 `README.md`。本文件只包含中文章节。
