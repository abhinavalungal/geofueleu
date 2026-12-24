# GeoFuelEU

**FuelEU Maritime compliance, assembled for you.** GeoFuelEU turns voyage data, DNV figures and VPS figures for vessels outside DNV into one view of where the fleet stands: balance, GHG intensity and penalty exposure, by vessel, period and pool.

The source code is private. This repository describes the application.

![Dashboard](screens/geofueleu-1-dashboard.png)

## My role

I worked on the application and its quarterly and annual reporting, helped consolidate the DNV, VPS and IMOS data, shaped the Fleet Ledger, Vessel Journey and pool-analysis workflows, and worked on period alignment, data checks and reporting outputs.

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
    A[IMOS: voyages and off-hire] --> D[Daily pipeline: clean and build]
    B[DNV: verified figures] --> D
    C[VPS: non-DNV vessels] --> D
    D --> E[(PostgreSQL)]
    E --> F[Period and balance rules]
    F --> G[Dashboard, Fleet Ledger, Vessel Journey, Pools, Annual view]
```

If the voyage download or cleaning step fails, the steps that depend on it are skipped, so stale data is never pushed.

### Figures you can trust

- **Clear order of precedence:** a figure entered by an administrator wins, then the DNV or VPS figure, then the voyage data.
- **Derived is labelled.** A penalty is calculated from FuelEU Article 23 only where none is reported, and is marked as derived.
- **A missing gross balance is never treated as zero.** It stays blank.
- **Counted once.** Several voyages can share one verified figure; all are shown, one is summed.

### Periods and views
- Quarters are cumulative from 1 January, plus an annual view.
- **Fleet Ledger:** one row per vessel period. **Annual Regulator:** one row per vessel, with GHG intensity averaged by fuel energy where every voyage reports it.
- **Vessel Journey:** each voyage opens into sea and port legs, built from its port calls.
- **Pools:** pool positions, off-pool groups and per-voyage pool figures.
- Tables export to Excel, one at a time or as a combined workbook.
- Master data is limited to administrators. Manual corrections are stored separately, so a data refresh does not overwrite them.

**Built with:** JavaScript, Python (pandas), Supabase / PostgreSQL, Veslink (IMOS) and DNV Veracity APIs.

## Screenshots

Sensitive values are masked.

![Fleet Ledger](screens/geofueleu-2-fleet-ledger.png)
![Vessel Journey](screens/geofueleu-3-vessel-journey.png)
![Pool positions](screens/geofueleu-4-pool-positions.png)
