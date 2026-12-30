# GeoFuelEU

**Three data sources, one reporting app.** GeoFuelEU is a data pipeline and web app for FuelEU Maritime reporting. It turns voyage data, DNV figures and VPS figures for vessels outside DNV into one view of where the fleet stands: balance, GHG intensity and penalty exposure, by vessel, period and pool.

The source code is private. This repository describes the application.

![Dashboard](screens/geofueleu-1-dashboard.png)

## My role

I built the data pipeline that consolidates the DNV, VPS and IMOS data, and worked on the application and its quarterly and annual reporting. I also shaped the Fleet Ledger, Vessel Journey and pool-analysis workflows, and worked on period alignment, data checks and reporting outputs.

### Skills used in this project

| Area | Skills and highlights |
|---|---|
| **Backend** | ![Full-Stack Development](https://img.shields.io/badge/Full--Stack_Development-1f6feb?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-1f6feb?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-1f6feb?style=flat-square) ![Python](https://img.shields.io/badge/Python-1f6feb?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-1f6feb?style=flat-square) ![REST API Integration](https://img.shields.io/badge/REST_API_Integration-1f6feb?style=flat-square)<br>Web app, an admin function in TypeScript and a daily pipeline from Veslink and DNV Veracity |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0f766e?style=flat-square) ![SQL & Database Design](https://img.shields.io/badge/SQL_%26_Database_Design-0f766e?style=flat-square)<br>Voyage tables on Supabase |
| **Security** | ![Authentication & Authorization](https://img.shields.io/badge/Authentication_%26_Authorization-b45309?style=flat-square) ![JWT](https://img.shields.io/badge/JWT-b45309?style=flat-square) ![OAuth2](https://img.shields.io/badge/OAuth2-b45309?style=flat-square)<br>Supabase sign-in, admin-only user management and row-level security |

## The problem

- Reporting data was spread across IMOS, DNV and VPS.
- A vessel changes company or code during a year, so its periods had to be worked out and aligned.
- Fleet totals, vessel periods and pool positions each needed a different view.
- Compliance balance and penalty exposure were hard to see clearly.

## What is now automatic

| Job | How GeoFuelEU handles it |
|---|---|
| Collecting data from three sources | A **daily** scheduled pipeline loads IMOS voyages, DNV figures and VPS figures. One command runs it by hand |
| Keeping the database clean | Each record is inserted, updated or skipped if unchanged, so reruns create no duplicates |
| Turning voyages into reporting periods | A new period opens when the company or vessel code changes |
| Carrying balances forward | Each period opens on the previous period's accrued balance |
| Spotting missing or doubtful figures | Ledger rows show whether each figure was matched, partly matched, missing or typed in |
| Knowing what still needs reporting | Only outstanding periods are listed, each with a repeatable ID |
| Chasing problems | Alerts flag sources that did not load, vessels that moved and voyages still waiting for a balance |

## How it works

```mermaid
flowchart LR
    A["Veslink IMOS report API"] --> X["Extract: raw snapshots"]
    X --> T["Transform: pandas"]
    T --> M["Build: voyage and leg tables"]
    B["DNV Veracity API"] --> L["Load: compare and upsert"]
    C["VPS figures: internal REST API, non-DNV vessels"] --> L
    M --> L
    L --> E[(PostgreSQL)]
    E --> R["Period and balance rules in the browser"]
    R --> G["Dashboard, Fleet Ledger, Vessel Journey, Pools"]
```

### Data pipeline

| Stage | What happens |
|---|---|
| **Extract** | Voyage and off-hire reports arrive as CSV over REST, with timeouts and retries, and are kept as timestamped snapshots. DNV data comes through OAuth 2.0 client credentials, 1,000 rows a page. Vessels outside DNV are fetched one by one, throttled |
| **Transform** | pandas normalises headers, dates and numbers. A row missing a key field is flagged, not dropped |
| **Load** | The live database schema is read at run time and columns are matched by name. Each row is compared on its business key (a leg row is keyed on voyage, sequence and fuel type), then inserted, updated or skipped, in batches of 500. It retries on rate limits and server errors, and never deletes |
| **Orchestrate** | Five steps, each in its own process. A failure skips the steps that depend on it, so stale data is never pushed. A run lock, a log per run and a status file show what happened |

### In the application

- **Fast loading:** tables are read in parallel pages and checked against the row count, falling back to page-by-page reading if they do not add up.
- **Sea and port legs are derived:** consecutive port calls become sea and port legs, and fuel burned comes from the change in fuel on board.
- **Audit trail:** manual corrections are appended, never overwritten, so a data refresh cannot erase them and every change keeps its author and time.

### Data rules

- **Clear order of precedence:** a figure entered by an administrator wins, then the DNV or VPS figure, then the voyage data.
- **Derived is labelled.** A penalty is calculated from FuelEU Article 23 only where none is reported, and is marked as derived.
- **A missing gross balance is never treated as zero.** It stays blank.
- **Counted once.** Several voyages can share one verified figure; all are shown, one is summed.

## Periods and views

- Quarters are cumulative from 1 January, plus an annual view.
- **Fleet Ledger:** one row per vessel period. **Annual Regulator:** one row per vessel, with GHG intensity averaged by fuel energy where every voyage reports it.
- **Vessel Journey:** each voyage opens into sea and port legs.
- **Pools:** pool positions, off-pool groups and per-voyage pool figures.
- Tables export to Excel, one at a time or as a combined workbook.
- Master data is limited to administrators.

**Built with:** JavaScript, TypeScript, Python (pandas), Supabase / PostgreSQL, Veslink (IMOS) and DNV Veracity APIs.

## Screenshots

Names and identifiers are masked. In order: Dashboard, Fleet Ledger, Pool positions, Vessel Journey. Click one to see it full size.

<p align="center">
<a href="screens/geofueleu-1-dashboard.png"><img src="screens/geofueleu-1-dashboard.png" width="49%" alt="Dashboard"></a>
<a href="screens/geofueleu-2-fleet-ledger.png"><img src="screens/geofueleu-2-fleet-ledger.png" width="49%" alt="Fleet Ledger"></a>
<a href="screens/geofueleu-4-pool-positions.png"><img src="screens/geofueleu-4-pool-positions.png" width="49%" alt="Pool positions"></a>
<a href="screens/geofueleu-3-vessel-journey.png"><img src="screens/geofueleu-3-vessel-journey.png" width="49%" alt="Vessel Journey: voyages with their sea and port legs"></a>
</p>
