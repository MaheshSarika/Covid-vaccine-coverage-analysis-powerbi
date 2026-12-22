# 💉 U.S. COVID-19 Vaccine Allocation & Coverage Analysis (Power BI)

An interactive Public Health / Business Intelligence dashboard built in Power BI to monitor **U.S. COVID-19 vaccine allocation, population coverage, vaccine-type distribution, state-level disparities, and 100% coverage forecast** across the allocation window **14-Dec-2020 to 19-Apr-2021** (Last Refresh: 19-Apr-2021).

## 🎯 Business Problem
Public health planners and federal/state stakeholders needed a single decision-support view to answer:
- How many vaccine doses have been allocated vs. how many are still needed to cover the U.S. population?
- Which states are leading or lagging in population coverage?
- How is allocation trending week-over-week, and which vaccine manufacturers (Pfizer, Moderna, J&J) dominate supply?
- When is each state / the nation projected to reach 100% population coverage?
- Where should future doses be prioritized to close coverage gaps?

Existing data was fragmented across allocation weeks, dose types (1st Dose vs. Final Dose), vaccine manufacturers, and states — making it difficult to track national progress and identify lagging regions in near real-time.

## 💡 Solution
Built a **2-page interactive Power BI report** with time-range filtering, dose-type toggle, state and vaccine-type slicers, geospatial coverage map, weekly allocation trend lines, vaccine-type mix visuals, forecast visuals, and a state-level drill-down table with tooltips.

## 📈 Key KPIs (as of 19-Apr-2021)
| Metric | Value |
|---|---|
| Total U.S. Population | 328.24M |
| 1st Dose Allocation | 132.22M |
| 1st Dose Still Needed | 196.02M |
| 1st Dose Population Covered | 40.28% |
| Final Dose Allocation | 131.71M |
| Final Dose Still Needed | 196.53M |
| Final Dose Population Covered | 40.13% |
| Population Covered by Vaccine | Pfizer 19.35% · Moderna 17.34% · J&J 3.44% |
| Expected 100% Coverage (National) | 06-Sep-2021 |
| Allocation Window | 14-Dec-2020 to 19-Apr-2021 |

## 📄 Dashboard Pages

### Page 1: National Vaccine Allocation Overview
- **KPI Cards**: Total Population (328.24M), 1st Dose Allocation/Covered/Need, Final Dose Allocation/Covered/Need
- **Population Covered breakdown**: Total 40.13% | Pfizer 19.35% | Moderna 17.34% | J&J 3.44%
- **Dose Allocation By Week**: line chart (1st Dose vs Final Dose), rising from ~3M in Dec 2020 to peaks of ~13M in Mar/Apr 2021
- **Vaccine Type By Week**: Pfizer, Moderna, J&J weekly supply trend
- **Final Dose Allocation By Vaccine Type** donut: Pfizer 64M (48.21%), Moderna 57M (43.22%), J&J 11M (8.56%)
- **Vaccine Allocated vs Population (Forecast)**: 0% → 75.75% projected coverage, Expected 100% on **06-Sep-2021**

### Page 2: State-Level Coverage & Drill-Down
- **Slicers**: Week of Allocation, Vaccine Type, State, Dose Type
- **Vaccine Coverage Map**: U.S. choropleth by Coverage % — Red (<32%), Yellow (>32% and <38%), Green (>42%)
- **Allocation and Forecast area chart**: Allocation vs Population (Jan–Sep 2021)
- **State Table**: Population, Allocation, Doses Needed, Population Covered %, Expected 100% On
- **Hover Tooltip Drill-Down** (e.g., Iowa): Population, Population Covered %, Vaccines Allocated/Needed, vaccine-type split (J&J/Moderna/Pfizer), weekly total allocation, Expected 100% Coverage date

## 🔍 Key Business Insights
1. **~40% national coverage gap**: As of 19-Apr-2021, only **40.13%** of the U.S. population (131.71M of 328.24M) was covered under Final Dose Allocation — **196.53M doses** still needed.
2. **Supply concentration in two manufacturers**: Pfizer (48.21%) and Moderna (43.22%) together account for **91.43%** of final dose allocation; J&J contributes only 8.56% — supply is heavily dependent on two mRNA manufacturers.
3. **Sharp weekly ramp-up**: Weekly dose allocation grew from ~3M in Dec 2020 to a peak of **13M** in late Mar/Apr 2021, reflecting accelerated federal distribution.
4. **Vaccine-type momentum shift**: Pfizer leads in weekly allocation (rising to 5.7M), Moderna stabilizes around 3.3–3.7M, while J&J spiked to ~4.9M in early April before dropping to 0.7M by 12-Apr-2021 — a supply volatility signal.
5. **State-level disparities**: **Alaska (60.84%)** leads coverage, while **Wyoming (39.72%)**, **Hawaii (39.76%)**, and **New Hampshire (39.84%)** trail — a ~21 percentage-point gap between best and worst states.
6. **Forecasted 100% coverage**: National 100% coverage is projected for **06-Sep-2021**; state-level forecasts range from **28-Jun-2021 (Alaska)** to **30-Aug-2021 (multiple states)** and **06-Sep-2021 (WY, HI, NH)**.
7. **Midwest lagging**: The coverage map highlights **Iowa, Illinois, and Pennsylvania** in red (<32% coverage), indicating priority regions for redistribution/outreach.
8. **Need vs Allocation math**: Doses needed (~196.5M) is ~1.5× current allocation (~131.7M), meaning at the current pace the remaining gap requires sustained weekly allocation of ~8–10M doses.

## 🛠️ Tech Stack & Skills Demonstrated
- **Power BI Desktop**: DAX measures, data modeling, slicers, bookmarks, custom tooltips, page navigation
- **Power Query**: Data cleaning, date/week transformation, state-level aggregation
- **Geospatial Analysis**: Choropleth map with conditional color thresholds
- **Forecasting**: Projected coverage % and Expected 100% Coverage date calculation
- **Public Health Analytics**: Allocation vs. need modeling, manufacturer mix, state benchmarking

## 📁 Repository Structure
├── COVID_Vaccine_Allocation.pbix # Power BI report file
├── RFP_Vaccines_Coverage_Analysis.pdf # Exported report snapshot
├── Dataset/ # Source data (if shareable)
├── Screenshots/ # Page 1 & Page 2 images
└── README.md
## 👤 Author
**[Mahesh S]**
- Email: [mahesh.s1@outlook.com]
- LinkedIn : [https://www.linkedin.com/in/mahesh-s-a58627188]
