# Gurgaon Traffic Violation & Revenue Optimization Analysis

An end-to-end diagnostic case study analyzing **1,000 Gurgaon traffic violation records** (`₹37,69,235` total issued fines) using **Advanced Microsoft Excel** and **Power Query** to uncover root causes behind repeat offenses, accident severity, and fine collection leakage.

---

## Project Objectives
1. **Violation & Accident Diagnostics:** Identify high-frequency infractions, accident drivers, and road/weather risk patterns across 15 Gurgaon locations.
2. **Repeat Offender & Deterrence Audit:** Evaluate repeat-offender behavior, license status gaps, and penalty escalation across prior violation tiers.
3. **Revenue Optimization:** Quantify paid vs. unpaid/disputed fine gaps and test whether higher fines deter repeat violations.
4. **Temporal & Seasonal Spike Analysis:** Track rush-hour, weekday/weekend, holiday/festival, and weather/monthly violation trends.

---

## Tools & Techniques Used
- **Data Cleaning & Outlier Handling (Power Query & Excel):** Cleaned and prepared data in **Power Query**, maintained progressive versioned `.xlsx` backups, applied upper-limit outlier capping on fine amounts (`New Fine Amount`), and filtered out low-sample noise (`No Helmet` at `6.30%` excluded from rate comparisons).
- **Feature Engineering:** Engineered custom `Day_Type` (`Festival/Holiday`, `Weekend`, `Weekday`) and `Season` (`Monsoon`, `Summer`, `Winter`) columns using nested `IF`, `COUNTIF`, and `WEEKDAY` formulas.
- **Multi-Dimensional Analysis:** Built Pivot Tables (`% of Row Total`, `% of Column Total`, `Average`, `Sum`), cross-tabulations, and trend charts.

---

## Key Cross-Stage Insights & Real-World Solutions

### 1. Shortcut-Driven Wrong-Side Driving & Inverted Penalty Deterrence
- **Finding:** **Wrong-Side Driving** is the #1 infraction (**20.50%** overall; **23.32%** among repeaters) and drives **20.59%** of accidents at the highest average speed (**64.7 km/h**), yet carries the **lowest average fine (`₹3,449`)** compared to **No Seatbelt (`₹4,002`, 21.98% accident share)**. It peaks on Dry/Slippery roads (**26.83%** each) during **Morning rush (29.76%)**, **May summer heat (26 cases)**, and **August monsoon jams (24 cases)**—especially on **NH-8**, **MG Road**, and **Sector 56**.
- **Solution:** Install physical lane dividers/bollards and redesign U-turns on **MG Road, NH-8, and Sector 56**; raise Wrong-Side Driving fine slabs; and deploy wrong-way ANPR cameras during morning and seasonal congestion windows.

### 2. Broken Penalty Escalation & Unlicensed Repeat Offenders (`34.30%` Repeat Rate)
- **Finding:** Repeat offenders account for **34.30%** (`343/1,000`) of all challans—concentrated in **Sohna Road (`42.25%` rate, 30 cases)**, **MG Road (27)**, **Sector 29 (27)**, and **Sikanderpur (27)**—led by **Wrong-Side Driving (23.32%)** and **Speeding (21.57%, peaking at 11 cases on Golf Course Road)**. Across `Previous_Violations` tiers `1 → 2 → 3`, average challan fines plateau around **`₹3,815`** (`₹3,341 → ₹3,816 → ₹3,815`), repeaters pay less on average (`₹3,594`) than first-timers (`₹3,861`), and average `Insurance_Penalty` **drops** (`₹2,846 → ₹2,713 → ₹2,632`). Moreover, **48.98%** of repeaters drive with **Expired (26.53%)** or **Suspended (22.45%)** licenses, led by **50+ (39.04%)** and **26–35 (35.34%)** age groups.
- **Solution:** Enforce progressive fine multipliers (+50% to +100%) and escalating insurance surcharges for `2+`/`3+` violations; link ANPR/checkpoint systems directly to Parivahan license records to impound vehicles of `Expired`/`Suspended` repeaters.

### 3. Severe Revenue Leakage (`66.54%` Uncollected Fines)
- **Finding:** Out of **`₹37.69 lakh`** in issued fines, only **33.46% (`₹12.61L`)** is collected (`Paid`), while **66.54% (`₹25.08L`)** remains stuck in **Unpaid (33.11%)** and **Disputed (33.43%)** status—heaviest among **Wrong-Side Driving (136)** and **Red-Light Jump (131)** across **Haryana (149)**, **Punjab (134)**, and **Rajasthan (126)** vehicles. High-fine areas like **Sector 56 (`₹4,164` avg, `30.99%` repeat)** and **Sohna Road (`₹4,101` repeat avg, `42.25%` repeat)** show no drop in repeat offenses.
- **Solution:** Link pending challans to **FASTag auto-deduction**, RC/insurance renewal blocks, and inter-state NCR recovery portals (`HR`, `PB`, `RJ`, `DL`, `UP`), and attach timestamped ANPR/body-cam photo evidence to reduce the `32.50%` dispute rate.

### 4. Weather, Work-Zone & Night/Festival Enforcement Blind Spots
- **Finding:** Violations peak in **August (105 challans)** and **January (97 challans)** vs. a low in **April (62)**. **Speeding** surges to **72.3 km/h** on Under Construction and **68.1 km/h** on Wet roads; **Red-Light Jumps (23.96%)** spike in Foggy/January conditions; and **Evening/Night** hours drive **57.72% of DUI** and **54.17% of Red-Light Jumps**, with **DUI** spiking on **Mondays (18.86%)**, **Thursdays (17.71%)**, **August (24 cases)**, and **Festival/Holiday windows (8.00% vs. 5.60% baseline)**.
- **Solution:** Shift from static daytime policing to dynamic patrols—deploy radar/speed calming on construction/wet stretches, fog-reflective signal beacons in winter, and breathalyzer + signal-camera patrols on evening/night corridors during Mon/Thu/Fri, August, and festival windows.

---

## Repository Structure
- `Gurgaon_Traffic_Violation_Analysis.xlsx` — Power Query cleaned dataset, feature-engineered columns, Pivot Tables, and charts.
- `README.md` — Project overview, methodology, key insights, and policy recommendations.
