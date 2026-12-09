<p align="center">
  <img src="assets/logo.png" alt="ZIEGLER LAB V9" width="128" />
</p>

<h1 align="center">ZIEGLER LAB V9</h1>

<p align="center">Internal browser demonstrator for procurement training and local order review, version 0.9.0.</p>

<p align="center">
  <a href="#readme-en"><img alt="English" src="https://img.shields.io/badge/English-EN-0F766E?style=for-the-badge" /></a>
  <a href="#readme-de"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-DE-0F766E?style=for-the-badge" /></a>
  <a href="#readme-zh"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-ZH-0F766E?style=for-the-badge" /></a>
</p>

<p align="center">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-React_19-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img alt="version" src="https://img.shields.io/badge/version-0.9.0-0F172A?style=flat-square" />
  <img alt="status" src="https://img.shields.io/badge/status-internal-B45309?style=flat-square" />
</p>

<a id="readme-en"></a>

## English

### Overview

ZIEGLER LAB V9 (`package.json` name `ziegler-lab`, version `0.9.0`) is an internal training and review interface for a procurement workflow. The UI is German, English, and Chinese. This repository is the static GitHub Pages package: a React 19 and Vite frontend, a shared action planner, and a local sandbox. It does not contain a tenant, credentials, live SAP data, or a gateway server.

### What it does

The product copy in `src/catalog.js` defines six agents:

- Negotiation Training Agent: fictional supplier conversations, Guided / Practice / Assessment modes, rule-based coach hints, manual events, and evidence-linked debriefs. It is not connected to a live model.
- BANF (purchase requisition), purchase order, order confirmation, delivery tracking, and invoice review on local cases. Purchase-order creation in this UI is a local draft. The local notice states that there is no SAP posting, no email sending, no payment, and no live model.
- Demo cases loaded from the hub: clean workflow, price and quantity variance, and late delivery. Demo data is marked fictional. The local engine expects a purchase-order number matching `4500` plus six digits; that pattern is a demonstrator convention, not a universal SAP rule.
- An enterprise workbench (`src/Enterprise.jsx`, `src/enterprise-client.mjs`) that defaults to the local sandbox in `shared/actions.mjs`. The sandbox exposes fictional orders, messages, and files. The client can also call a separately hosted HTTP(S) gateway for `/api/v1/capabilities`, purchase orders, Graph messages and files, and action preview, approve, and execute. A `file://` page refuses a real gateway. This repository does not ship that gateway: there is no `server/` directory, and `package.json` has no gateway script.
- Shared actions: `sap.createRequisition`, `sap.createPurchaseOrder`, and `graph.createDraft`. In the sandbox these do not write to SAP and do not send mail. The enterprise copy states that this version does not send mail, post invoices, or pay.

### Repository layout

- `src/` — UI, catalog copy, procurement engine, enterprise client.
- `shared/actions.mjs` — action validation and the in-browser sandbox planner.
- `tests/engine.test.mjs`, `tests/actions.test.mjs` — tests run by `npm test`.
- `scripts/pack-html.mjs` — packs the production build into one HTML file.
- `index.html` — Vite development entry. It is not the prebuilt site.
- `dist/` — `npm run build` output. GitHub Actions publishes this directory only.
- `site/` — prebuilt static copy for a no-build Pages publish.
- `.github/workflows/pages.yml` — `npm ci`, `npm test`, `npm run build`, deploy `dist/`.
- `docs/` — `INTEGRATION.md`, `openapi.json`, `TEST_REPORT.md`, `PRODUCTION_CHECKLIST.md`, `CHANGELOG.md`, and a browser report JSON file.
- `DISTRIBUTION.md`, `THIRD_PARTY_NOTICES.txt`, `SHA256_MANIFEST.json`.

### Requirements

- For development and rebuilds: Node.js `^20.19.0 || >=22.12.0` and npm, as declared in `package.json` `engines`.
- Dependencies: `react` and `react-dom`. Dev dependency: `vite`.
- `npm ci` needs network access. `node_modules` is not stored in the repository.
- The single-file HTML build needs only a browser with JavaScript. No Node.js is required to open it.

### Quick start

```bash
npm ci
npm test
npm run dev
npm run build
npm run preview
npm run html
```

`npm run dev` and `npm run preview` bind the host `127.0.0.1`. `npm run html` builds `dist/` and writes `ZIEGLER_LAB_V9_DE_EN_ZH.html` in the repository root. `vite.config.js` sets `base` to `./`, so built assets use relative paths.

GitHub Pages, from `.github/workflows/pages.yml`: push to `main` (or run the workflow manually), set Pages to GitHub Actions, and confirm that Actions publishes `dist/` only. Do not publish the development `index.html` by itself. A no-build alternative is to publish the contents of `site/` from a repository root. Pages can be public. Do not put real orders, personal data, or secrets in this site.

### Notes

- Treat every demo record as fictional. Copying an enterprise order into a local case clears review flags and can persist if browser memory is enabled.
- Local case import, as stated in the UI copy, accepts JSON up to 2 MB and at most 100 cases, and replaces the local case list. The delivery editor stops at 500 receipts. The sandbox planner keeps plans for five minutes (`ttlMs` 300000), at most 300 plans, and 500 in-memory events. Idempotency in that planner is process memory only.
- The enterprise UI states a maximum of 20 listed items and no automatic full synchronization. The sandbox itself returns a fixed fictional set, not a live mailbox or SAP query.
- Sidebar collapse is `Alt+[` (left) and `Alt+]` (right). Collapsing does not clear the training session.
- `docs/INTEGRATION.md` describes gateway configuration that is not implemented in this repository. Use it only when IT supplies a separate gateway. Do not commit tokens or `.env` files.
- This repository has no `LICENSE` file.
- `README.en.md`, `README.de.md`, and `README.zh.md` repeat the matching language section as standalone documents.

<a id="readme-de"></a>

## Deutsch

### Überblick

ZIEGLER LAB V9 (`package.json`: Name `ziegler-lab`, Version `0.9.0`) ist eine interne Trainings- und Prüfansicht für einen Beschaffungsablauf. Die Oberfläche ist Deutsch, Englisch und Chinesisch. Dieses Repository ist das statische GitHub-Pages-Paket: React 19, Vite, eine gemeinsame Aktionsplanung und eine lokale Sandbox. Mandant, Zugangsdaten, echte SAP-Daten und ein Gateway-Server sind nicht enthalten.

### Funktionsumfang

Die Produkttexte in `src/catalog.js` definieren sechs Agents:

- Negotiation Training Agent: fiktive Lieferantengespräche, Modi Guided / Practice / Assessment, regelbasierte Coach-Hinweise, manuelle Ereignisse und eine Auswertung anhand der Gesprächsbelege. Es ist kein Live-Modell angebunden.
- BANF, Bestellung anlegen, Auftragsbestätigung, Liefertermin und Rechnung auf lokalen Fällen. „Bestellung anlegen“ erzeugt hier nur einen lokalen Entwurf. Der lokale Hinweis sagt ausdrücklich: kein SAP-Buchen, kein E-Mail-Versand, keine Zahlung, kein Live-Modell.
- Demofälle aus der Agent-Zentrale: sauberer Ablauf, Preis- und Mengenabweichung, verspätete Lieferung. Demodaten sind als fiktiv gekennzeichnet. Die lokale Engine erwartet eine Bestellnummer aus `4500` plus sechs Ziffern. Das ist eine Demonstrator-Konvention, keine allgemeine SAP-Regel.
- Ein Arbeitsbereich SAP / Microsoft 365 (`src/Enterprise.jsx`, `src/enterprise-client.mjs`). Standard ist die lokale Sandbox in `shared/actions.mjs` mit fiktiven Bestellungen, Nachrichten und Dateien. Der Client kann zusätzlich ein getrennt betriebenes HTTP(S)-Gateway für `/api/v1/capabilities`, Bestellungen, Graph-Nachrichten und -Dateien sowie Aktionsvorschau, Genehmigung und Ausführung aufrufen. Unter `file://` ist ein echtes Gateway gesperrt. Dieses Repository liefert das Gateway nicht: kein Verzeichnis `server/`, kein Gateway-Skript in `package.json`.
- Gemeinsame Aktionen: `sap.createRequisition`, `sap.createPurchaseOrder`, `graph.createDraft`. In der Sandbox schreiben sie nicht nach SAP und senden keine E-Mail. Die Oberflächentexte sagen, dass diese Version weder Mail versendet noch Rechnungen bucht oder Zahlungen ausführt.

### Verzeichnisstruktur

- `src/` — Oberfläche, Katalogtexte, Beschaffungsengine, Enterprise-Client.
- `shared/actions.mjs` — Aktionsprüfung und Sandbox-Planer im Browser.
- `tests/engine.test.mjs`, `tests/actions.test.mjs` — Tests von `npm test`.
- `scripts/pack-html.mjs` — packt den Produktionsbuild in eine HTML-Datei.
- `index.html` — Vite-Entwicklungseinstieg, nicht die vorgebaute Site.
- `dist/` — Ausgabe von `npm run build`. GitHub Actions veröffentlicht nur dieses Verzeichnis.
- `site/` — vorgebaute statische Kopie für eine Veröffentlichung ohne Build.
- `.github/workflows/pages.yml` — `npm ci`, `npm test`, `npm run build`, Deployment von `dist/`.
- `docs/` — `INTEGRATION.md`, `openapi.json`, `TEST_REPORT.md`, `PRODUCTION_CHECKLIST.md`, `CHANGELOG.md` und ein JSON-Bericht zum Browserlauf.
- `DISTRIBUTION.md`, `THIRD_PARTY_NOTICES.txt`, `SHA256_MANIFEST.json`.

### Voraussetzungen

- Für Entwicklung und Neubau: Node.js `^20.19.0 || >=22.12.0` und npm, siehe `engines` in `package.json`.
- Abhängigkeiten: `react` und `react-dom`. Dev-Abhängigkeit: `vite`.
- `npm ci` braucht Netzzugriff. `node_modules` liegt nicht im Repository.
- Die Einzeldatei-HTML braucht nur einen Browser mit JavaScript. Node.js ist dafür nicht nötig.

### Schnellstart

```bash
npm ci
npm test
npm run dev
npm run build
npm run preview
npm run html
```

`npm run dev` und `npm run preview` binden den Host `127.0.0.1`. `npm run html` baut `dist/` und schreibt `ZIEGLER_LAB_V9_DE_EN_ZH.html` ins Repository-Stammverzeichnis. `vite.config.js` setzt `base` auf `./`; gebaute Assets verwenden relative Pfade.

GitHub Pages gemäß `.github/workflows/pages.yml`: auf `main` pushen oder den Workflow manuell starten, als Pages-Quelle GitHub Actions wählen und prüfen, dass nur `dist/` veröffentlicht wird. Die Entwicklungs-`index.html` nicht allein veröffentlichen. Ohne Build den Inhalt von `site/` im Stamm eines Veröffentlichungs-Repositories bereitstellen. Pages kann öffentlich sein. Keine echten Bestellungen, personenbezogenen Daten oder Geheimnisse auf diese Site legen.

### Hinweise

- Jeden Demo-Datensatz als fiktiv behandeln. Eine übernommene Enterprise-Bestellung wird ein lokaler Fall, Prüfmarken werden zurückgesetzt und können bei aktiviertem Browser-Gedächtnis gespeichert werden.
- Der Import lokaler Fälle akzeptiert laut Oberflächentext JSON bis 2 MB und höchstens 100 Fälle und ersetzt die lokale Fallliste. Der Liefereditor stoppt bei 500 Zugängen. Der Sandbox-Planer hält Pläne fünf Minuten (`ttlMs` 300000), höchstens 300 Pläne und 500 Ereignisse im Speicher. Die Idempotenz gilt nur in diesem Prozessspeicher.
- Die Enterprise-Oberfläche nennt höchstens 20 Listeneinträge und keine automatische Vollsynchronisierung. Die Sandbox liefert einen festen fiktiven Satz, keine Live-Abfrage von Postfach oder SAP.
- Seitenleisten: `Alt+[` links, `Alt+]` rechts. Einklappen löscht die Trainingssitzung nicht.
- `docs/INTEGRATION.md` beschreibt eine Gateway-Konfiguration, die in diesem Repository nicht implementiert ist. Nur verwenden, wenn die IT ein getrenntes Gateway bereitstellt. Tokens und `.env` nicht committen.
- Eine `LICENSE`-Datei ist nicht vorhanden.
- `README.en.md`, `README.de.md` und `README.zh.md` wiederholen den jeweiligen Sprachabschnitt als eigenständige Dokumente.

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
- `README.en.md`、`README.de.md` 和 `README.zh.md` 分别以独立文档重复对应语言章节。
