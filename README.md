# Sales Activity & Performance Dashboard

A fully self-contained, single-file HTML dashboard for tracking sales activity, targets, and delivered-not-invoiced (DNI) data. No server, no dependencies to install — open the file in any modern browser and upload your Excel/CSV files.

---

## Features

- **Multi-tab layout** — Activity, Achievement, Scoreboard, DNI, and Division Managers tabs
- **Three data sources** — Activity file, Sales/Achievement file, and DNI file uploaded separately
- **Global filters** — Filter by Division, Employee, and Month across all tabs simultaneously
- **DNI tracking** — Pending delivered-not-invoiced rows with cumulative YTD totals, donut charts by division and employee, and a month-to-month breakdown table + chart
- **Month-to-Month DNI Breakdown** — Per-month DNI gross with a running cumulative column, dual-series bar/line chart with a toggle, fully responsive to filters
- **KPI cards** — YTD totals, achievement rates, top performers, and DNI exposure
- **Division Manager view** — Per-division manager scorecards with BUM note quality scoring
- **AI Executive Summary** — One-click summary generated from the currently filtered data
- **Dark/light mode** — Toggle in the top bar
- **Download template** — Export a clean copy of the dashboard

---

## Getting Started

1. Download `Dashboard_v8.html`
2. Open it in Chrome, Edge, or Firefox
3. Upload your data files using the upload buttons at the top:
   - **Activity File** — sales activity log
   - **DNI File** — delivered-not-invoiced pending rows
   - **Sales File** — invoiced sales and achievement data
4. Use the Division, Employee, and Month filters to explore the data

---

## Required File Columns

**Activity File**

| Column | Notes |
|--------|-------|
| Date | Transaction date |
| Employee Name | Salesperson name |
| Division Name | Business unit |
| Calls, Visits, Demos, ... | Activity metrics |

**DNI File**

| Column | Notes |
|--------|-------|
| Date | Delivery date |
| Voucher | Document reference |
| CustomerAC.Name | Customer account |
| Division.Name | Business unit |
| Employee.Name | Salesperson |
| Item.Name | Product/item |
| Gross | Value |
| status | Must contain `Pending` rows |

**Sales / Achievement File**

| Column | Notes |
|--------|-------|
| Sales Document Date | Invoice date (used for time filters) |
| Employee Name | Salesperson |
| Division Name | Business unit |
| Gross | Invoiced value |
| Target | Monthly target |

> Column names are flexible — the dashboard uses alias matching and will accept common variations.

---

## Tech Stack

- Vanilla HTML, CSS, JavaScript — zero build step
- [Chart.js](https://www.chartjs.org/) — charts (loaded from CDN)
- [SheetJS (xlsx)](https://sheetjs.com/) — Excel file parsing (loaded from CDN)
- Anthropic Claude API — AI Executive Summary feature

---

## Version History

| Version | Highlights |
|---------|-----------|
| v8 | Month-to-month DNI breakdown table + dual-series chart with Bar/Line toggle |
| v7 | Cumulative DNI running totals, division manager cards |
| v6 | Multi-select global filters with search and count badges |
| v5 | Three distinct data sources (Activity, DNI, Sales), cross-tab filtering |
| v4 | Excel-style per-column dropdown filters |
| v3 | Initial multi-tab layout |

---

## License

Internal use. Not for redistribution.
