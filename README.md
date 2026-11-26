<div align="center">

<img src="./assets/retora-full.svg" alt="Retora Management System" width="380" />

### Automotive Parts Store, Inventory & Operations Suite

[![Latest Release](https://img.shields.io/github/v/release/Yankokem/retora-releases?style=for-the-badge&color=A31D1D)](https://github.com/Yankokem/retora-releases/releases/latest)
![Windows](https://img.shields.io/badge/Windows-Server_%26_Desktop-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Android](https://img.shields.io/badge/Android-Mobile_App-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Compliance](https://img.shields.io/badge/PH_Ready-BIR_%26_DOLE-1F2937?style=for-the-badge)
![Repo](https://img.shields.io/badge/Release_Channel-Public_Binaries-4B5563?style=for-the-badge)

</div>

---

Public release channel for **Retora Management System** installers and update manifests.  
Source code is private; only compiled Windows installers, Android APKs, and updater metadata are hosted under [Releases](https://github.com/Yankokem/retora-releases/releases).

## Applications

| App | Platform | Purpose | Artifact |
| :--- | :--- | :--- | :--- |
| **Retora MS Server** | Windows (x64) | Central host, encrypted company database, LAN sync, backups, and client update server | `retora-server-*-setup.exe` |
| **Retora Desktop** | Windows (x64) | Full back-office, POS counter, accounting, purchasing, HR/payroll, and reporting terminal | `retora-desktop-*-setup.exe` |
| **Retora Mobile** | Android | Companion floor scanner, POS helper, stock recount, stock in/out, and field receivables | `retora-mobile-*.apk` |

## Core Features

- **Point of Sale & Register Shifts** — Barcode/manual item lookup, retail/wholesale/fleet/VIP tiers, split payments, outsourced item tracking, customer credit, invoice editing/reassignment, full voids, and shift Z-readings.
- **FIFO Inventory & Non-Inventory** — Multi-word search across parts/OEM/cross-ref/fitment, stock lots, storage bins, product photos/webcam capture, label & barcode printing (with optional store/brand logos and product photos), plus a separate Non-Inventory/Reference catalog with configurable exclusions and two-way transfers.
- **Supplier Pricelists & AI Ingestion** — Multi-supplier cost comparison, spreadsheet/CSV bulk import, and AI-assisted extraction from supplier price-list photos and PDFs.
- **Purchasing & Payables** — Purchase orders, vendor bills, bill payments, bill credits, and BIR Form 2307 withholding tax tracking.
- **Receivables & Customer Checks** — Credit ledgers, batch FIFO collection receipts, statements of account, quotes/sales orders, credit memos, finance charges, and post-dated check clearing/deposit tracking.
- **Philippine Payroll & Compliance** — Attendance, leave/holiday calendars, cash advances, DOLE overtime/holiday multipliers, and statutory SSS/WISP, PhilHealth, Pag-IBIG, and BIR TRAIN calculations.
- **Financial & Statutory Reports** — Sales breakdowns, daily input/output/in-out summaries, overprice monitoring, BIR Annual Inventory Schedule (dynamic tax rate + spot-audit sampling), Income Statement, Balance Sheet, and CSV/PDF export.
- **Local-First Reliability & Updates** — Single-server LAN collision guard, `.rms` portable encrypted company profiles, scheduled backups, and one-click LAN update distribution from GitHub Releases.

## Pages & Modules

### Retora Desktop

| Area | Pages & Tabs |
| :--- | :--- |
| **Daily Operations** | Dashboard, Work Calendar, Shift Logbook, Point of Sale, Sales Transactions, Receipt Template |
| **Control Center** | Approvals Queue, Active User Sessions, Floor Operations, Audit History |
| **Inventory** | Products, Product Details, Non-Inventory & Reference, Categories, Brands, Barcode & Label Designer |
| **Purchasing** | Procurement & Auto-Restock, Purchase Orders, Vendor Bills, Suppliers, Reference / Pricelists, Stock Movements, Smart Catalog Ingestion |
| **Customers & Returns** | Customer Accounts, Accounts Ledger, Customer Checks Register, Statement of Account, Quotes & Sales Orders, Returns & Refunds |
| **Employees & Payroll** | Employees, Roles & Permissions, Attendance, Payroll, Cash Advances, SSS / PhilHealth / Pag-IBIG / Remittances |
| **Insights & System** | Reports (Sales, Inventory, Daily Input/Output, In & Out, OP Monitor, Accounts & Credit, Financials), Archive, Activity Log, Company Profile, Settings |

### Retora Mobile

- **Setup & Auth** — LAN auto-discovery (Wi-Fi prioritized), manual host/port pairing, role-gated login
- **Dashboard & Lookup** — Store summary, live connection status, quick part & pricelist scanner
- **Scanner & POS** — Camera barcode scanning, cart container sync with desktop POS, price-tier checks
- **Stock & Floor Audit** — Stock-In / Stock-Out movements, physical recount checklist, relabel requests
- **Receivables & Returns** — Customer accounts, invoice payments, transaction lookup, returns filing

### Retora MS Server

- **Host Console** — `.rms` company profile launcher & manager, live LAN IP/port status, connected terminal monitor, automated `.rms` backup scheduler, and GitHub-to-LAN update stager (`server.yml`, `latest.yml`, and APK staging)

## Changelog

### v1.0.1
- **Crash & Error Logging** — Added automatic local error logs plus privacy-safe Supabase error reporting across Server, Desktop, and Mobile (tagged by company name, device name, app, and version).
- **In-Place Upgrades** — Aligned Server, Desktop, and Mobile builds to `1.0.1` for direct setup upgrades and GitHub auto-updater distribution.

### v1.0.0
- Initial public release packages for Retora MS Server (Windows), Retora Desktop (Windows), and Retora Mobile (Android).
