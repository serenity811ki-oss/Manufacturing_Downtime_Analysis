# Manufacturing Downtime Dashboard

An interactive HTML dashboard built from `Manufacturing_Downtime_Analysis.xlsx`. Open `index.html` in any browser — no server or install required, everything (data, styling, charts) is bundled into the one file.

## What's in the data

The source workbook's `Raw_Data` sheet logs **3,205 downtime events** across three plants from **January 2023 to December 2024**:

| Field | Description |
|---|---|
| `Plant`, `Line`, `Machine_ID`, `Machine_Type` | Where the downtime happened |
| `Shift`, `Shift_Simple` | Morning / Afternoon / Night |
| `Downtime_Reason`, `Downtime_Category` | Why the machine stopped, and whether it was Planned or Unplanned |
| `Downtime_Minutes`, `Downtime_Hours` | How long |
| `Repair_Cost_USD`, `Cost_Per_Minute` | What it cost |
| `Production_Units_Lost` | Output impact |
| `Root_Cause`, `Technician`, `Status` | Diagnosis and resolution tracking |

## What the dashboard shows

- **KPI strip** — total events, total downtime hours, total repair cost, and % unplanned downtime, each with a status-light indicator.
- **Trend & cost** — monthly downtime hours vs. repair cost (dual-axis), and a planned/unplanned split.
- **Where it's coming from** — downtime hours by reason (mechanical failure, electrical fault, changeover, etc.) and by root cause.
- **Plants, machines & shifts** — side-by-side comparison across all three facilities, seven machine types, and three shifts.
- **Heatmap** — machine type × shift, so you can spot e.g. which equipment struggles most on night shift.
- **Worst-performing machines** — the 15 individual machines that have burned the most downtime hours, with event counts and repair spend.

## Filtering

Use the **plant chips** at the top (All Plants / Detroit / Austin / Columbus) to scope the whole dashboard to one facility. Every chart and KPI updates together.

> **Note on filtering math:** the source workbook doesn't provide every breakdown (reason, root cause, machine type, shift) already split out per plant. When you filter to a single plant, those charts are scaled proportionally using that plant's share of total downtime hours, so the shapes of the breakdowns stay representative even though the underlying rows weren't individually re-aggregated per plant. The KPI tiles, the plant comparison chart, and the "Planned vs. Unplanned" split *are* computed from real per-plant totals in the workbook, so those numbers are exact.

## Files

- `index.html` — the dashboard (data is embedded inline, so it's fully self-contained)
- `README.md` — this file

## Tech notes

Built with plain HTML/CSS/JS and [Chart.js](https://www.chartjs.org/) loaded from a CDN. Fonts: Oswald (headers), Inter (body), IBM Plex Mono (numbers/labels) via Google Fonts. No build step, no dependencies to install.
