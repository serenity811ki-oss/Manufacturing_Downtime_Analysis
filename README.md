# 🏭 Downtime Control — Manufacturing Reliability & Cost Analytics

**An interactive analytics dashboard that turns 3,205 raw downtime logs from three manufacturing plants into a live decision-support tool — surfacing $1.56M in repair spend, 3,511 lost production hours, and the exact machines, shifts, and root causes driving them.**

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Focus](https://img.shields.io/badge/domain-manufacturing%20analytics-orange)
![Stack](https://img.shields.io/badge/stack-Python%20%7C%20SQL%20%7C%20Power%20BI%20%7C%20JS-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

> 🔗 **[Live Dashboard Demo](#)** &nbsp;·&nbsp; 📊 **[Power BI Report](#)** &nbsp;·&nbsp; 📁 **[Dataset](#)**

---

## 📌 Table of Contents

1. [Executive Summary](#-executive-summary)
2. [The Business Problem](#-the-business-problem-why-downtime-is-a-boardroom-issue)
3. [Project Objectives](#-project-objectives)
4. [Dataset Description](#-dataset-description)
5. [Technologies Used](#-technologies-used)
6. [Project Architecture & Workflow](#-project-architecture--workflow)
7. [Data Analysis Process](#-data-analysis-process)
8. [Manufacturing KPIs Explained](#-manufacturing-kpis-explained-simply)
9. [Dashboard Preview](#-dashboard-preview)
10. [Key Insights](#-key-insights-business-value)
11. [Business Recommendations](#-business-recommendations)
12. [Future Improvements](#-future-improvements)
13. [Repository Structure](#-repository-structure)
14. [Installation & Setup](#-installation--setup)
15. [Skills Demonstrated](#-skills-demonstrated)
16. [About Me](#-about-me)
17. [Contact](#-contact)

---

## 📊 Executive Summary

Every hour a machine sits idle on a production floor, a plant is paying full labor and overhead cost for **zero output**. This project analyzes two years (Jan 2023 – Dec 2024) of downtime records across **three manufacturing plants** — Detroit, Austin, and Columbus — to answer the questions operations leaders actually lose sleep over:

- *Which plant, machine, and shift is bleeding the most money?*
- *How much of our downtime is actually preventable?*
- *Where should the next maintenance dollar go?*

The result is a **live, filterable analytics dashboard** (built on a Python/SQL data pipeline and visualized in both a custom web dashboard and Power BI) that converts 3,205 individual downtime events into a small set of KPIs, trends, and root-cause breakdowns that any plant manager or executive can read in under two minutes.

**Headline numbers from the analysis period:**

| Metric | Value |
|---|---|
| Total downtime events | **3,205** |
| Total downtime hours | **3,511.4 hrs** (~146 full days) |
| Total repair & downtime cost | **$1,566,789.75** |
| Average cost per downtime hour | **$446.21** |
| Share of downtime that was unplanned | **65.5%** |
| Estimated production units lost | **311,178 units** |
| Events still pending resolution | **660 (20.6%)** |

The business value isn't the dashboard itself — it's what it makes visible: **unplanned, preventable downtime is costing over $1M across two years**, concentrated in a handful of machines, machine types, and root causes that are now identifiable and actionable.

---

## 🏗 The Business Problem: Why Downtime is a Boardroom Issue

In discrete and process manufacturing, uptime is revenue. When a CNC machine, hydraulic press, or conveyor line stops unexpectedly, the cost isn't just the repair invoice — it cascades:

- **Lost throughput** — every idle hour is unmade product; this dataset alone shows an estimated **311,178 units lost** to downtime.
- **Labor cost without output** — operators and technicians are still on the clock while machines are silent.
- **Overtime and expediting costs** — lost schedule time is often recovered with premium labor or rushed shipping.
- **Missed delivery commitments** — repeated downtime erodes customer trust and can trigger contractual penalties.
- **Compounding maintenance debt** — when root causes go unaddressed (as flagged by the **"Unknown"** and **"Not Documented"** root-cause categories in this dataset), the same failures repeat.

Most plants *track* downtime in a CMMS or on paper logs, but few plants **analyze it systematically** to separate signal from noise — which machine types are chronic offenders, which shift patterns correlate with failures, and which root causes are worth a capital project versus a five-minute fix. That analytical gap is what this project closes.

---

## 🎯 Project Objectives

1. **Consolidate** downtime logs from three plants into a single, clean, analysis-ready dataset.
2. **Quantify** the true cost of downtime — in hours, dollars, and lost units — at the plant, machine, shift, and reason level.
3. **Diagnose** root causes, not just symptoms, to separate mechanical failure from process, human, and supply-chain issues.
4. **Visualize** the findings in a way non-technical stakeholders (plant managers, ops directors, finance) can act on immediately.
5. **Recommend** specific, prioritized interventions rather than generic "reduce downtime" advice.
6. **Demonstrate** how data analytics — SQL for aggregation, Python for cleaning/modeling, Power BI/JS for visualization — turns operational exhaust data into a maintenance and capital-planning tool.

### How data analytics helps
Raw downtime logs are just timestamps and free-text reason codes — useless to a decision-maker at scale. Analytics adds value by:
- **Aggregating** thousands of micro-events into monthly trends and plant/machine comparisons.
- **Normalizing** cost and time so plants of different sizes can be compared fairly (cost/hour, events/machine).
- **Segmenting** downtime into Planned vs. Unplanned so leadership can see how much is truly avoidable.
- **Ranking** machines, reasons, and root causes so maintenance budgets are spent on the highest-impact items first.
- **Surfacing patterns** (e.g., shift-level or machine-type-level heatmaps) invisible in row-by-row log review.

---

## 🗂 Dataset Description

The underlying dataset is a downtime event log covering **three plants over 24 months (2023–2024)**, with **3,205 records**. Each row represents a single downtime event.

| Column | Description | Example |
|---|---|---|
| `Machine_ID` | Unique identifier for the asset | `MC-0031` |
| `Machine_Type` | Equipment category | CNC Machine, Hydraulic Press, Conveyor Belt, Packaging Unit, Welding Robot, Injection Molder, Robotic Arm |
| `Plant` | Facility where the event occurred | Plant A – Detroit, Plant B – Austin, Plant C – Columbus |
| `Shift_Simple` | Shift during which downtime occurred | Morning, Afternoon, Night |
| `Downtime_Category` | Whether the stoppage was scheduled | Planned, Unplanned |
| `Downtime_Reason` | Primary logged reason | Mechanical Failure, Electrical Fault, Changeover/Setup, Material Shortage, Scheduled Maintenance, Operator Error, Sensor/Software Error, Quality Inspection Hold, Power Outage |
| `Root_Cause` | Deeper diagnostic classification | Calibration drift, Overheating, Lubrication failure, Software glitch, Human error, Worn component, Supplier delay, Power grid issue, Lack of preventive maintenance |
| `Technician` | Technician assigned to the event (or Unassigned) | R. Alvarez |
| `Status` | Resolution state | Resolved, Pending |
| `Downtime_Hours` | Duration of the event | 3.2 |
| `Repair_Cost` | Associated repair/labor cost ($) | 1,450.00 |
| `Units_Lost` | Estimated production units lost to the event | 210 |
| `Event_Date` | Date/timestamp of the event, rolled up to `Year_Month` for trending | 2024-03 |

### Assumptions made during analysis
- Where `Technician` was blank, events were reclassified as **"Unassigned"** rather than dropped, since an unassigned repair is itself an operational signal (accountability gap), not missing data to discard.
- Where `Root_Cause` was blank or ambiguous, records were tagged **"Unknown"** / **"Not Documented"** and retained as their own category rather than imputed — misattributing root cause would be worse than acknowledging the data gap.
- `Units_Lost` is treated as an estimate derived from downtime duration and standard machine cycle/output rates, not a directly metered figure — used for directional impact, not exact production accounting.
- Cost figures are assumed to be **fully loaded** (parts + labor), consistent across plants for comparability; no currency or regional cost-of-labor adjustment was applied.
- Shifts were simplified to three buckets (Morning/Afternoon/Night) from more granular shift-code data for readability at the executive level.

---

## 🛠 Technologies Used

| Layer | Tools |
|---|---|
| **Data storage & querying** | SQL (aggregation, joins, KPI calculation views) |
| **Data cleaning & preparation** | Python (pandas, numpy) |
| **Statistical/exploratory analysis** | Python (pandas, matplotlib/seaborn for exploration) |
| **Business Intelligence dashboard** | Power BI (DAX measures, drill-through, plant/date slicers) |
| **Custom interactive web dashboard** | HTML5, CSS3, vanilla JavaScript, Chart.js |
| **Version control** | Git & GitHub |

This project intentionally uses **two visualization layers** — Power BI for stakeholders who live in the Microsoft BI ecosystem, and a lightweight, dependency-free **JavaScript/Chart.js dashboard** (`index.html`) that runs in any browser with zero installation, for quick sharing, portfolio demonstration, or embedding in an intranet page.

---

## 🏛 Project Architecture & Workflow

```
┌────────────────────┐     ┌──────────────────────┐     ┌────────────────────────┐
│   Raw Downtime      │     │   SQL / Python        │     │   Aggregated KPI &      │
│   Event Logs         │ →  │   Cleaning &           │ →  │   Breakdown Tables       │
│  (3 plants, 2 years) │     │   Transformation       │     │  (monthly, by plant,     │
│                       │     │  (dedupe, standardize, │     │   machine, reason,       │
│                       │     │   handle nulls, join)  │     │   root cause, shift)     │
└────────────────────┘     └──────────────────────┘     └────────────┬───────────┘
                                                                        │
                                                     ┌──────────────────┴──────────────────┐
                                                     │                                      │
                                          ┌──────────▼──────────┐              ┌────────────▼────────────┐
                                          │   Power BI Report     │              │  Interactive Web          │
                                          │  (drill-down, slicers, │              │  Dashboard (index.html)   │
                                          │   exec summary view)   │              │  Chart.js, plant filters   │
                                          └────────────────────────┘              └──────────────────────────┘
```

**Workflow summary:**
1. Ingest raw event-level logs from each plant (CSV/CMMS export).
2. Clean and standardize in Python — fix inconsistent category labels, parse dates, handle missing technicians/root causes, remove duplicate event IDs.
3. Use SQL to build reusable aggregation queries/views: monthly trend, by-plant, by-machine-type, by-reason, by-root-cause, by-shift, machine × shift heatmap, and worst-offender machine rankings.
4. Feed the aggregated tables into **Power BI** for the executive-facing report and into a **precomputed JSON payload** that powers the standalone JavaScript dashboard — so the web dashboard loads instantly with no live database dependency.
5. Both outputs expose the same filtering logic (by plant) so the story is consistent whether a stakeholder opens Power BI or the web page.

---

## 🔍 Data Analysis Process

**1. Data Cleaning**
- Standardized inconsistent text values (e.g., machine type naming, plant naming) into a controlled vocabulary.
- Parsed and validated event dates; rolled up to `Year_Month` for trend analysis.
- Flagged and retained (rather than silently dropped) missing `Technician` and `Root_Cause` values as explicit categories — a blank field in maintenance data is often meaningful (no one was dispatched; no one diagnosed the failure).
- Checked for duplicate event records and out-of-range values (e.g., negative or implausible downtime durations).

**2. Data Preparation**
- Engineered a binary `Downtime_Category` (Planned vs. Unplanned) as the single most important business lens — planned downtime is a cost of doing business; unplanned downtime is the controllable target.
- Derived `avg_cost_per_hour` and `avg_downtime_min` as normalized comparison metrics so plants and machine types of different scale could be compared fairly.
- Built a `Machine_Type × Shift` cross-tabulation to detect whether failures cluster around specific shift/equipment combinations.

**3. KPI Calculation**
- Aggregated at multiple grains — monthly, by plant, by machine, by machine type, by reason, by root cause, by shift, by technician, by status — so the same underlying data answers questions at whatever altitude the audience needs (CFO wants total cost; plant manager wants worst machine; maintenance lead wants root cause).
- Calculated **% Unplanned Downtime** as a headline reliability KPI, since it's the clearest single indicator of how much of the cost base is avoidable versus scheduled.
- Ranked machines by total downtime hours and cost to produce a "worst-performing assets" list — the natural starting point for a maintenance prioritization conversation.

---

## 📐 Manufacturing KPIs Explained (Simply)

| KPI | What it means | Why it matters |
|---|---|---|
| **Total Downtime Hours** | Total time machines were not producing | Direct measure of lost capacity |
| **Total Repair Cost** | Dollars spent on parts + labor for downtime events | Direct hit to maintenance budget and margin |
| **% Unplanned Downtime** | Share of downtime that wasn't scheduled | The portion that's genuinely fixable through better maintenance and reliability practices |
| **Avg. Cost per Downtime Hour** | Repair cost ÷ downtime hours | Lets you compare "expensive" vs. "frequent" downtime — a machine can have few events that are each very costly |
| **Units Lost** | Estimated production volume forfeited to downtime | Translates machine hours into the language finance and sales care about — output |
| **Pending Events** | Downtime events not yet resolved/closed | A backlog signal — open work orders represent unmitigated risk of repeat failure |
| **MTTR (Mean Time to Repair)** *(derivable extension)* | Average duration of a downtime event | Indicates how efficiently the maintenance team responds and resolves issues |
| **Root Cause Distribution** | Breakdown of *why* failures happen, beneath the surface-level reason | Moves the conversation from "the machine broke" to "the machine broke because of calibration drift" — which is what's actually fixable |

---

## 🖥 Dashboard Preview

> 📸 *Add screenshots to `assets/screenshots/` and update the image paths below. Suggested captures: full dashboard overview, trend & cost panel, root cause breakdown, machine × shift heatmap, worst-performing machines table, and the Power BI report page.*

### 1. Executive KPI Strip
![KPI Overview](assets/screenshots/kpi-overview.png)
*At-a-glance view of total events, hours, cost, and % unplanned downtime — colored status lights (green/amber/red) give an instant health read before anyone drills into detail.*

### 2. Trend & Cost — Monthly Downtime Hours vs. Repair Cost
![Trend Chart](assets/screenshots/trend-cost.png)
*A dual-axis view showing whether cost is rising faster than hours (a sign of increasingly severe failures) or tracking proportionally (a sign of consistent, predictable maintenance spend).*

### 3. Where It's Coming From — Reason & Root Cause
![Reason and Root Cause](assets/screenshots/reason-rootcause.png)
*Separates the *what* (Downtime Reason, e.g., Mechanical Failure) from the *why* (Root Cause, e.g., Calibration Drift, Overheating) — the distinction that turns a maintenance log into a diagnostic tool.*

### 4. Plants, Machines & Shifts
![Plant Machine Shift](assets/screenshots/plant-machine-shift.png)
*Side-by-side comparison identifying which plant, which equipment category, and which shift carry the heaviest downtime load.*

### 5. Machine Type × Shift Heatmap
![Heatmap](assets/screenshots/heatmap.png)
*Darker cells flag equipment/shift combinations losing the most hours — useful for targeting shift-specific training, staffing, or preventive maintenance scheduling.*

### 6. Worst-Performing Machines
![Worst Machines Table](assets/screenshots/worst-machines.png)
*A ranked "hit list" of the individual assets driving the most cost and downtime — the direct input to a capital replacement or overhaul prioritization decision.*

### 7. Power BI Executive Report
![Power BI Report](assets/screenshots/powerbi-report.png)
*A Microsoft Power BI version of the analysis for stakeholders who consume reporting inside the existing BI ecosystem, with the same plant-level drill-through logic.*

---

## 💡 Key Insights (Business Value)

- **Two out of every three downtime hours were unplanned (65.5%).** That is the single biggest lever in this dataset — planned maintenance is a manageable line item, but unplanned failures are the ones driving overtime, expediting, and schedule risk.
- **Plant C – Columbus accounts for nearly half of all downtime hours and cost** (1,676.7 hrs / $720,355 — roughly double Plant B's totals), despite not having double the events at nearly the same rate, signaling that Columbus's failures run longer and more expensive per event, not just more frequent.
- **Mechanical Failure is both the most frequent *and* the most expensive reason category** (987.4 hours, **$770,872** in cost) — nearly half of total repair spend traces back to this single reason, making it the clearest starting point for a targeted reliability program.
- **CNC Machines are the single largest cost center by equipment type** (960.2 hours, $452,734), ahead of Packaging Units and Welding Robots — a strong signal for where preventive maintenance investment would have the highest payback.
- **Downtime is not a shift problem — it's spread almost evenly across Morning, Afternoon, and Night** (each between 1,158–1,177 hours), which rules out "bad shift" as the root story and points instead toward equipment- and process-level causes.
- **Calibration drift, overheating, and incorrect setup parameters are the top three root causes**, together accounting for roughly 1,000 hours of downtime — all three are addressable through preventive maintenance and operator process discipline rather than capital replacement.
- **481 hours of downtime were handled with no technician assigned** — more than any single named technician — indicating a dispatch or work-order accountability gap that likely extends resolution time.
- **660 events (20.6%) remain in Pending status**, representing an open backlog of unresolved maintenance work and unmitigated repeat-failure risk sitting on the books.
- The single worst-performing machine, **MC-0031 (CNC Machine, Plant C)**, logged 125.4 hours and nearly **$61,000** in repair cost alone — comparable to the annual cost of a part-time maintenance technician, spent instead on repeatedly fixing one asset.

---

## ✅ Business Recommendations

1. **Launch a targeted reliability program for Mechanical Failure and CNC Machines.** These two categories represent the largest concentration of cost. Even a 15–20% reduction here would recover well over $100K in repair spend.
2. **Investigate Plant C – Columbus operations specifically**, not just at the aggregate level — its cost-per-event and hours-per-event outpace the other two plants, suggesting either older equipment, staffing gaps, or process differences worth a site-level audit.
3. **Address the top three root causes (calibration drift, overheating, incorrect setup) through a standardized preventive maintenance checklist and operator setup training** — these are process fixes, not capital expenditures, and represent the fastest payback opportunity in the dataset.
4. **Close the "Unassigned technician" gap** by reviewing dispatch/work-order assignment practices — untracked ownership of repairs is correlated with longer resolution times and repeat failures.
5. **Prioritize capital replacement or overhaul decisions using the worst-performing machines list** rather than gut feel — MC-0031 and similar chronic offenders should be evaluated for repair-vs-replace economics.
6. **Reduce the 20.6% pending backlog** with a maintenance SLA (e.g., resolve or triage within X business days) to prevent open issues from becoming repeat unplanned failures.
7. **Set a formal target to shift the Planned/Unplanned mix** (currently 34.5% / 65.5%) toward planned maintenance — every percentage point moved from unplanned to planned is downtime brought under schedule and budget control.

---

## 🚀 Future Improvements

- **Predictive Maintenance (Machine Learning):** Train a failure-prediction model (e.g., gradient boosting or survival analysis) on machine age, prior failure history, and root-cause patterns to flag high-risk assets *before* they fail, rather than analyzing downtime after the fact.
- **Real-Time Dashboards:** Replace the current periodic-refresh dashboard with a live-streaming view connected directly to plant SCADA/CMMS systems, so downtime events appear on the dashboard within minutes, not at month-end.
- **IoT Sensor Integration:** Incorporate vibration, temperature, and current-draw sensor data from machines (especially CNC and hydraulic equipment, the top offenders here) to detect anomalies like the "overheating" and "calibration drift" root causes *before* they cause a stoppage.
- **Automated Anomaly Alerts:** Build threshold- and model-based alerting (email/Slack/Teams) that notifies maintenance leads when a machine's downtime pattern deviates from its historical baseline.
- **Cost Forecasting:** Extend the monthly trend model into a forward-looking forecast of expected repair spend by plant, to support annual maintenance budgeting.
- **Root Cause NLP Classification:** Apply text classification to free-text maintenance notes (where available) to auto-tag root causes more granularly than the current fixed category list, reducing the "Unknown"/"Not Documented" share.
- **Technician Performance & Workload View:** Add a technician-level dashboard to balance workload, identify training needs, and reduce the "Unassigned" repair share.

---

## 📁 Repository Structure

```
downtime-control-analytics/
│
├── index.html                  # Standalone interactive dashboard (HTML/CSS/JS + Chart.js)
├── style.css                   # Dashboard styling (if separated from index.html)
├── script.js                   # Dashboard interactivity & chart rendering (if separated)
│
├── data/
│   ├── raw/                    # Original, unmodified downtime event logs
│   └── processed/               # Cleaned dataset + aggregated KPI tables (CSV/JSON)
│
├── sql/
│   ├── 01_create_views.sql      # Views for monthly, plant, machine, reason aggregates
│   └── 02_kpi_queries.sql       # Headline KPI calculation queries
│
├── python/
│   ├── data_cleaning.py         # Cleaning & standardization pipeline
│   ├── kpi_analysis.py          # KPI and aggregate table generation
│   └── requirements.txt         # Python dependencies
│
├── powerbi/
│   └── downtime_report.pbix     # Power BI executive report
│
├── assets/
│   └── screenshots/             # Dashboard and report screenshots used in this README
│
└── README.md                    # You are here
```

---

## ⚙ Installation & Setup

**1. Clone the repository**
```bash
git clone https://github.com/your-username/downtime-control-analytics.git
cd downtime-control-analytics
```

**2. View the interactive web dashboard (no install required)**
```bash
# Simply open in a browser
open index.html        # macOS
start index.html        # Windows
```
The dashboard is fully self-contained — the aggregated data is embedded directly in the page, so it loads instantly with no server or database connection needed.

**3. Reproduce the data pipeline (Python + SQL)**
```bash
# Create a virtual environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# Install dependencies
pip install -r python/requirements.txt

# Run the cleaning and KPI generation pipeline
python python/data_cleaning.py
python python/kpi_analysis.py
```

**4. Explore the Power BI report**
- Open `powerbi/downtime_report.pbix` in Power BI Desktop.
- Refresh the data source to point at your local `data/processed/` output if you're using your own dataset.

---

## 🧠 Skills Demonstrated

**Technical**
- SQL for data aggregation, KPI views, and multi-dimensional grouping
- Python (pandas/numpy) for data cleaning, transformation, and preparation
- Dashboard/BI development in Power BI (DAX measures, slicers, drill-through)
- Front-end data visualization using JavaScript and Chart.js (custom dual-axis charts, heatmaps, filterable views)
- Data modeling — designing aggregation tables that serve multiple audiences from one source of truth
- Git/GitHub version control and project documentation

**Business & Domain**
- Manufacturing operations literacy — downtime categorization, maintenance workflows, shift structures
- Translating raw operational data into KPIs that map to financial and productivity impact
- Root-cause thinking — distinguishing symptoms (Downtime Reason) from underlying drivers (Root Cause)
- Prioritization frameworks — using data (not intuition) to rank machines and issues for maintenance investment
- Executive communication — building dashboards and narratives for audiences ranging from maintenance technicians to plant managers to finance leadership
- Continuous improvement mindset — framing analysis around actionable recommendations, not just descriptive reporting

---

## 👤 About Me

I'm a **Manufacturing Data Analyst** with over **15 years of experience** spanning plant floor operations, maintenance and reliability, and data analytics. My background bridges two worlds that don't always talk to each other: the operational reality of a production floor — where downtime, changeovers, and repair costs are lived daily — and the analytical discipline of SQL, Python, and BI tools that can turn that operational chaos into clear, decision-ready insight.

Over the course of my career, I've worked alongside maintenance teams, plant managers, and operations leadership to understand *why* manufacturing analytics projects succeed or fail: they succeed when the analysis speaks the language of the plant floor (hours, cost, machines, shifts) and connects directly to a decision — which machine to fix, which shift to staff differently, which root cause to attack first.

This project reflects that philosophy. It isn't built to showcase charts for their own sake — it's built the way I'd build a tool for a plant manager who has five minutes between meetings and needs to know exactly where the next dollar of maintenance budget should go.

I'm currently seeking opportunities as a **Manufacturing Data Analyst / Operations Analytics** professional where I can apply this combination of shop-floor domain expertise and modern analytics tooling to reduce downtime, improve reliability, and support data-driven manufacturing decisions.

---

## 📫 Contact

- **GitHub:** [github.com/your-username](https://github.com/your-username)
- **Portfolio:** [your-portfolio-site.com](https://your-portfolio-site.com)
- **LinkedIn:** [linkedin.com/in/your-profile](https://linkedin.com/in/your-profile)
- **Email:** your.email@example.com

---

*If you found this project useful or interesting, consider giving it a ⭐ — and feel free to reach out if you'd like to discuss manufacturing analytics, reliability, or how this approach could apply to your plant's data.*
