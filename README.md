# GeoFuelEU

A fleet compliance and commercial web application for FuelEU Maritime reporting. It brings **DNV, VPS and IMOS** data together into quarterly and annual views of the fleet.

The source code is private. This repository describes the application.

## Features

- **Dashboard**: fleet GHG intensity, net days, compliance balance and penalty exposure, with pool summaries.
- **Fleet Ledger**: one row per vessel period, with checks for records that do not match.
- **Vessel Journey**: voyage-by-voyage breakdown for a single vessel.
- **Annual Regulator**: annual reporting workspace.
- **Pool positions**: pool-level compliance position and the vessels behind it.
- **Periods**: Q1, Q2, Q3, Q4 and annual.

## How it works

```mermaid
flowchart LR
    A[DNV] --> D[Source mapping and validation]
    B[VPS] --> D
    C[IMOS] --> D
    D --> E[SQL reporting and period aggregation]
    E --> F[GeoFuelEU web application]
    F --> G[Q1 to Q4 and annual views]
```

## Screenshots

Vessel, client, pool and staff names, identifiers, money and compliance balance figures are masked.

![Dashboard](screens/geofueleu-1-dashboard.png)
![Fleet Ledger](screens/geofueleu-2-fleet-ledger.png)
![Vessel Journey](screens/geofueleu-3-vessel-journey.png)
![Pool positions](screens/geofueleu-4-pool-positions.png)
