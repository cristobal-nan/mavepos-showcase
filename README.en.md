[Español](README.md) · **English** · [Portfolio case study](https://cristobal-nanjari.vercel.app/en/projects/mavepos)

# MavePOS — Offline-First Windows POS & Multi-Store ERP Suite (Showcase)

**MavePOS** is a commercial **Windows** desktop application engineered to operate locally without internet connectivity (transactional SQLite in WAL mode and a write-through RAM catalog cache scaling to 50,000 products), featuring hybrid thermal printing, hardware-bound offline licensing, and a lazy-loaded multi-store ERP suite with deferred synchronization via Google Drive Desktop.

Proprietary **closed-source** commercial software ([`LICENSE`](LICENSE)): this repository serves exclusively as a **technical and product showcase** (architecture, design decisions, benchmarks, automated test results, and real UI captures); source code and installers are private.

**Role & responsibilities:** end-to-end solo engineering — retail requirements discovery, process and data architecture, POS/ERP module implementation, commercial hardware integration, branch deployment, and continuous evolution (`v1.0.0` → `v1.0.16`).

---

## Key Metrics & Scope (`v1.0.16` · snapshot `2026-11-26`)

| Dimension | Scope & source |
| :--- | :--- |
| **Commercial operation** *(author-reported)* | Deployed across **2 retail branches** (~5,500 SKUs per store); **one branch records 1,200+ monthly sales** (1,276 sales measured in one month of Monday–Saturday operation) |
| **Deployment & sync** *(current architecture)* | Local POS operates without internet; no custom backend server or additional cloud infrastructure fees in the current deployment (deferred multi-branch sync via Google Drive Desktop when connectivity is available) |
| **Benchmarks up to 50,000 SKUs** *(measured in Electron harness)* | **8.5 ms p95** typing latency in Catalog (F2) and **8.3 ms p95** in Quick Search (F10) using a DOM/frame interaction proxy · **0 long tasks** (> 50 ms) *(other scenarios detailed in [`docs/benchmarks-and-qa.md`](docs/benchmarks-and-qa.md))* |
| **Automated test results** *(documented in `v1.0.16`)* | **1,118 / 1,118 passing tests** across **99 suites** (Vitest under the real Electron binary + real `better-sqlite3`; pass rate, not line/branch coverage) |
| **Persistence & schema evolution** | SQLite 3 (WAL + Foreign Keys ON) · **27 incremental migrations** · rotating online backups via `db.backup()` |
| **Automated UI audit** *(tested resolutions & themes)* | **390 / 390 passing states** in automated WCAG AA contrast, focus, and geometric stability checks (768p / 900p / 1080p, Light & Dark) |

---

## Interface Preview

| Sales (F1) — Light Mode | Sales (F1) — Dark Mode (Deep Slate) |
| :---: | :---: |
| ![Sales F1 screen in Light Mode](assets/screenshots/01-ventas-claro.png) | ![Sales F1 screen in Deep Slate Dark Mode](assets/screenshots/11-ventas-oscuro.png) |

| Warehouse ERP — Multi-Store Consolidated Catalog | Reports & Analytics (F5) |
| :---: | :---: |
| ![Multi-store consolidated catalog ERP](assets/screenshots/06-bodega-consolidado-claro.png) | ![Reports and Analytics F5 dashboard](assets/screenshots/09-reportes-claro.png) |

> All screenshots use a synthetic demonstration catalog. Explore all **14 annotated captures (10 Light + 4 Dark)** in **[`docs/gallery.md`](docs/gallery.md)** *(Spanish)*.

---

## System Modules

### Core POS (Base edition — local offline operation)
- **Sales (F1) & Quick Search (F10):** permanent USB HID barcode autofocus, concurrent SQLite-persisted pending tickets (`standby`), cash/card/transfer/mixed checkout, globally unique sequential receipts (`folio`), and 30-day product exchanges.
- **Products (F2):** `simple | variable | variation` hierarchy with smart grouping/ungrouping and cascading updates, N:M suppliers, in-RAM search engine (`%` AND fragments + leading-zero tolerance), and Excel (`.xlsx`) import/export.
- **Inventory (F3):** relative and absolute count adjustments with customizable keyboard reason shortcuts, low-stock alerts, daily movement reports, and an immutable chronological Kardex.
- **Cash Register Reconciliation (F4):** physical Chilean currency denomination counting, separate top-up cash drawer reconciliation, effective-date bank deposits, and daily logs with live open-shift previews.
- **Reports (F5) & Settings (F6):** period KPIs, sales trends, payment breakdowns, top products, hybrid thermal printing (ESC/POS 58/80mm + Windows Spooler RAW + optional A4), and rotating backups via `db.backup()`.

### Modular ERP Suite (Lazy-loaded runtime)
- **Customers & Accounts Receivable:** Chilean RUT validation (Modulo 11), credit limits, credit sales at checkout (without distorting expected drawer cash), atomic cash payments into the active shift, and auditable credit reversals with store-credit balances.
- **Warehouse & Multi-Store Logistics:** Complex vs. Simple Warehouse roles (including *Pure Warehouse* mode without checkout), deferred atomic JSON snapshot sync via Google Drive Desktop, **Smart Distribution** based on pack size and min stock, **Transfer Desk** with an F3 allocation ledger and durable partial dispatch without double deduction, separate **Unlisted Extras** tracking, audited **Inbox** physical reception, and **Consolidated Catalog** with live batch homologation (`patch_batch_*.json`).

---

## System Architecture

![MavePOS general architecture diagram](assets/diagrams/arquitectura-general.png)

| Layer | Key technologies | Responsibility |
| :--- | :--- | :--- |
| **Renderer Process** | React 18 · TypeScript 5 · Zustand · Tailwind CSS · Recharts | Operational F1–F6/F10 views, write-through RAM cache (`memoryCatalogStore`), DOM-windowed tables, and lazy-loaded ERP chunks |
| **Preload Bridge** | Electron 31 (`contextIsolation: true`) | Strictly typed IPC bridge segregated between Core POS and on-demand ERP channels |
| **Main Process** | Electron / Node.js · `better-sqlite3` (WAL) | `IMMEDIATE` transactions, 27 migrations, business validation, decoupled `ErpRuntime`, offline licensing, and consistent backups |
| **Peripherals & Sync** | `node-thermal-printer` · Windows Spooler RAW (C# GDI) · SheetJS · Google Drive Desktop | 58/80mm thermal receipts, RJ11 cash drawer pulse, USB HID scanner, `.xlsx` exchange, and atomic multi-store JSON packets |

---

## Orthogonal Edition Matrix (ADR-0012)

A single codebase governs 4 combinations of **Edition** and **Topology** while keeping the base POS static dependency graph clean:

| Tier | Edition | Topology | Status |
| :--- | :--- | :--- | :--- |
| **1. Single-Register POS** | `pos` | 1 standalone PC (local SQLite) | In production |
| **2. Single-Register POS + ERP** | `erp` | 1 PC + Multi-Store Drive Sync | In production |
| **3. Multi-Register POS** | `pos` | 1 LAN Server + N client registers | Planned (Phase 3) |
| **4. Multi-Register POS + ERP** | `erp` | Full suite + LAN topology | Planned (Phase 3–4) |

---

## Technical Showcase Documentation

Deep-dive engineering guides are organized under [`docs/`](docs/) *(written in Spanish)*:

| Document | Contents |
| :--- | :--- |
| **[`docs/architecture.md`](docs/architecture.md)** | Electron process isolation, write-through RAM cache, conceptual domain model, hybrid printing, and deferred multi-store sync flow |
| **[`docs/adrs-summary.md`](docs/adrs-summary.md)** | Sanitized summary of key Architectural Decision Records (Context → Decision → Trade-off) |
| **[`docs/benchmarks-and-qa.md`](docs/benchmarks-and-qa.md)** | Electron benchmark harness methodology, Before/After tables (10k–50k SKUs), automated UI audit, and 1,118-test breakdown |
| **[`docs/design-system.md`](docs/design-system.md)** | Deep Slate UI system, 4 orthogonal accents, 14px typographic floor, `tabular-nums`, dimensional stability, and keyboard ergonomics |
| **[`docs/gallery.md`](docs/gallery.md)** | Complete annotated walkthrough of all 14 real screenshots (Light & Dark modes) |

---

## Author & Licensing

- **Author:** **Cristóbal Nanjarí** — [Portfolio](https://cristobal-nanjari.vercel.app/en) · [Case study](https://cristobal-nanjari.vercel.app/en/projects/mavepos) · [GitHub](https://github.com/cristobal-nan)
- **License:** All Rights Reserved — proprietary closed-source commercial software. See [`LICENSE`](LICENSE).
