# UK Road Safety Analysis — Power BI Dashboard

## Overview
Interactive 3-page Power BI dashboard analysing 2 million UK road 
accidents from 2005 to 2007, built to identify patterns in accident 
severity, weather conditions, road types, and geographic distribution.

**Tool:** Microsoft Power BI Desktop  
**Dataset:** UK Road Safety — Accidents and Vehicles (Kaggle)  
**Records:** 2,000,000+ accident records across 2005–2007  

---

## Dashboard Pages

### Page 1 — Overview
High-level KPIs and headline trends including total accidents, 
total casualties, fatal accidents, and accidents by day of week 
and month.

![Overview Dashboard] ![alt text](overview_dashboard-1.png)
### Page 2 — Conditions Analysis
Deep dive into how weather conditions and lighting affect both 
accident frequency and severity. Includes fatal rate percentage 
by light condition.

![Conditions Analysis]![alt text](conditions_and_time_analysis-1.png)

### Page 3 — Road & Location Analysis
Breakdown of accidents and fatal rates by road type, speed limit, 
and urban vs rural classification.

![Road Location Analysis] ![alt text](road_type_and_speed_analysis-1.png)

---

## Key Findings

**Finding 1 — Fine weather produces the most accidents but 
wet conditions produce proportionally more fatal outcomes.**  
Drivers are more cautious in poor weather, reducing total volume 
but not eliminating severity. Fine weather creates overconfidence.

**Finding 2 — 30mph zones account for the highest accident 
volume but 70mph roads have the highest fatal rate.**  
High traffic density at 30mph generates more collisions, but 
impact severity at 70mph makes those accidents far more lethal.

**Finding 3 — Rural roads produce nearly twice the fatal rate 
of urban roads despite lower traffic volumes.**  
Higher speeds, narrower roads, and longer emergency response 
times combine to make rural accidents disproportionately deadly.

---

## DAX Measures Created

| Measure | Purpose |
|---|---|
| Total Accidents | COUNTROWS of full dataset |
| Total Casualties | SUM of Number_of_Casualties |
| Fatal Accidents | CALCULATE filtered to Fatal severity |
| Serious Accidents | CALCULATE filtered to Serious severity |
| Avg Casualties Per Accident | DIVIDE total casualties by total accidents |
| Fatal Rate % | Percentage of accidents resulting in fatality |

---

## Skills Demonstrated
- Power Query data cleaning and type conversion
- DAX measures using CALCULATE, DIVIDE, SWITCH, YEAR, MONTH
- Conditional columns for categorical mapping
- Slicers for interactive year filtering
- Multi-page dashboard design
- Stacked bar, line, donut, column, and bar chart visuals