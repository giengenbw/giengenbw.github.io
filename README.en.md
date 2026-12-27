<p align="center">
  <img src="assets/logo.png" alt="z-lab V9" width="128" />
</p>

<h1 align="center">z-lab V9</h1>

<p align="center">Internal browser demonstrator for procurement training and local order review, version 0.9.0.</p>

## Overview

z-lab V9 (`package.json` name `z-lab`, version `0.9.0`) is an internal training and review interface for a procurement workflow. The UI is German, English, and Chinese. This repository is the static GitHub Pages package: a React 19 and Vite frontend, a shared action planner, and a local sandbox. It does not contain a tenant, credentials, live SAP data, or a gateway server.

## What it does

The product copy in `src/catalog.js` defines six agents:

- Negotiation Training Agent: fictional supplier conversations, Guided / Practice / Assessment modes, rule-based coach hints, manual events, and evidence-linked debriefs. It is not connected to a live model.
- BANF (purchase requisition), purchase order, order confirmation, delivery tracking, and invoice review on local cases. Purchase-order creation in this UI is a local draft. The local notice states that there is no SAP posting, no email sending, no payment, and no live model.
- Demo cases loaded from the hub: clean workflow, price and quantity variance, and late delivery. Demo data is marked fictional. The local engine expects a purchase-order number matching `4500` plus six digits; that pattern is a demonstrator convention, not a universal SAP rule.
- An enterprise workbench (`src/Enterprise.jsx`, `src/enterprise-client.mjs`) that defaults to the local sandbox in `shared/actions.mjs`. The sandbox exposes fictional orders, messages, and files. The client can also call a separately hosted HTTP(S) gateway for `/api/v1/capabilities`, purchase orders, Graph messages and files, and action preview, approve, and execute. A `file://` page refuses a real gateway. This repository does not ship that gateway: there is no `server/` directory, and `package.json` has no gateway script.
- Shared actions: `sap.createRequisition`, `sap.createPurchaseOrder`, and `graph.createDraft`. In the sandbox these do not write to SAP and do not send mail. The enterprise copy states that this version does not send mail, post invoices, or pay.

## Quick start

```bash
npm ci
npm test
npm run dev
npm run build
npm run preview
npm run html
```

`npm run html` builds `dist/` and writes `z-lab_V9_DE_EN_ZH.html` in the repository root.

See the main [README.md](README.md) for full details.
