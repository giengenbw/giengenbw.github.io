<p align="center">
  <img src="assets/logo.png" alt="ZIEGLER LAB V9" width="128" />
</p>

<h1 align="center">ZIEGLER LAB V9</h1>

<p align="center">Internal browser demonstrator for procurement training and local order review, version 0.9.0.</p>

<p align="center">
  <a href="./README.en.md"><img alt="English" src="https://img.shields.io/badge/English-EN-0F766E?style=for-the-badge" /></a>
  <a href="./README.de.md"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-DE-334155?style=for-the-badge" /></a>
  <a href="./README.zh.md"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-ZH-334155?style=for-the-badge" /></a>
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
- The combined document is `README.md`. This file is the English section only.
