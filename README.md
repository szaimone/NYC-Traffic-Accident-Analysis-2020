# 🚦 NYC Traffic Accident Analysis 2020

## 📌 Project Overview

This project analyzes **74,881 motor vehicle collision records** reported by the New York City Police Department (NYPD) from January to August 2020. The goal was to identify accident patterns, contributing factors, high-risk vehicle types, and monthly trends to support data-driven traffic safety decisions.

This is my **third data analytics portfolio project**, built using Microsoft Excel.

---

## 🎯 Business Questions Answered

1. Where do most accidents happen — on main streets or off-road locations?
2. What are the top reasons for NYC accidents?
3. How do injuries and fatalities trend across months?
4. Which vehicle types are most commonly involved in causing accidents?
5. Which vehicle types are most commonly hit in accidents?

---

## 📊 Dataset

- **Source:** [Maven Analytics Data Playground — NYC Traffic Accidents](https://mavenanalytics.io/data-playground)
- **Original Source:** NYPD Motor Vehicle Collision Reports
- **Rows:** 74,881 collision records
- **Time Period:** January — August 2020
- **Columns:** 22 fields (after cleaning)

| Column                        | Description                                |
| ----------------------------- | ------------------------------------------ |
| CRASH DATE                    | Date of the collision                      |
| CRASH TIME                    | Time of the collision                      |
| BOROUGH                       | NYC borough where collision occurred       |
| ON STREET NAME                | Main road where collision occurred         |
| OFF STREET NAME               | Off-road location where collision occurred |
| STREET NAME                   | Combined street name (ON or OFF street)    |
| ACCIDENT LOCATION TYPE        | On Street or Off Street classification     |
| NUMBER OF PERSONS INJURED     | Total persons injured                      |
| NUMBER OF PERSONS KILLED      | Total persons killed                       |
| TOTAL PERSONS AFFECTED        | Sum of injured and killed                  |
| NUMBER OF PEDESTRIANS INJURED | Pedestrians injured                        |
| NUMBER OF PEDESTRIANS KILLED  | Pedestrians killed                         |
| NUMBER OF CYCLIST INJURED     | Cyclists injured                           |
| NUMBER OF CYCLIST KILLED      | Cyclists killed                            |
| NUMBER OF MOTORIST INJURED    | Motorists injured                          |
| NUMBER OF MOTORIST KILLED     | Motorists killed                           |
| CONTRIBUTING FACTOR VEHICLE 1 | Primary cause of accident                  |
| CONTRIBUTING FACTOR VEHICLE 2 | Secondary cause of accident                |
| VEHICLE TYPE CODE 1           | Type of primary vehicle involved           |
| VEHICLE TYPE CODE 1 (CLEAN)   | Standardized primary vehicle type          |
| VEHICLE TYPE CODE 2           | Type of secondary vehicle involved         |
| VEHICLE TYPE CODE 2 (CLEAN)   | Standardized secondary vehicle type        |

---

## 🛠️ Tools Used

- **Microsoft Excel** — Data cleaning, Pivot Tables, Charts, Dashboard, Slicers

---

## 🧹 Data Cleaning Steps

### Columns Removed

- `ZIP CODE` — 34% blank, not needed for analysis
- `LATITUDE` / `LONGITUDE` / `LOCATION` — not useful in Excel without mapping tools
- `CROSS STREET NAME` — 52% blank
- `CONTRIBUTING FACTOR VEHICLE 3, 4, 5` — over 90% blank (most accidents involve 1-2 vehicles)
- `VEHICLE TYPE CODE 3, 4, 5` — over 90% blank

### Columns Added

- `STREET NAME` — combined ON STREET NAME and OFF STREET NAME using `=IF(H2<>"", H2, J2)` formula
- `ACCIDENT LOCATION TYPE` — categorized each accident as "On Street" or "Off Street"
- `TOTAL PERSONS AFFECTED` — sum of injured and killed per accident
- `VEHICLE TYPE CODE 1 (CLEAN)` — standardized 272 unique vehicle type entries into clean categories
- `VEHICLE TYPE CODE 2 (CLEAN)` — same standardization applied to secondary vehicle

### Data Standardization

- Filled blank `BOROUGH` values with "Unknown"
- Filled blank `CONTRIBUTING FACTOR VEHICLE 1 & 2` with "Unspecified"
- Standardized `VEHICLE TYPE CODE 1 & 2` — consolidated 272 messy entries (abbreviations, typos, brand names, incomplete text) into clean vehicle categories
- Brand name entries (e.g. Chevrolet, Ford) categorized as "Other" as specific vehicle type could not be determined
- Documented all cleaning decisions in Notes sheet

---

## 📈 Key Findings

### 1. Accident Location

- **74% of accidents (55,444) occurred on main streets** vs 26% (19,437) off-street
- Off-street accidents include parking lots, driveways and private property

### 2. Top Causes of Accidents

- **Driver Inattention/Distraction is the #1 known cause** at 19,123 accidents
- 19,775 accidents had Unspecified causes — highlighting gaps in NYPD data collection
- Following Too Closely (5,202) and Failure to Yield Right-of-Way (4,815) rank 3rd and 4th
- Passing or Lane Usage Improper rounds out the top 5 at 2,840 accidents

### 3. Monthly Trends

- **April had the fewest injuries (1,310)** — likely reflecting COVID-19 lockdown effects reducing traffic
- **July had the most injuries (4,339)** — summer months show highest accident impact
- **June recorded the highest monthly fatalities** at 32 killed
- 144 total people were killed across the 8-month period

### 4. Vehicle Types — Primary (Causing Accidents)

- **Sedans are the most common primary vehicle** at 34,749 accidents
- Station Wagon/SUV follows at 27,541
- Together they account for **83% of all primary vehicles**
- Taxis rank 3rd at 2,805 — notable given NYC's heavy taxi traffic

### 5. Vehicle Types — Secondary (Getting Hit)

- **Sedans are also the most common vehicle being hit** (23,154)
- **Bikes appear 2,300 times as Vehicle 2** but far less as Vehicle 1 — confirming cyclists are more often victims than at-fault drivers
- 21,269 Unknown Vehicle 2 entries indicate single-vehicle crashes

### 6. Borough Distribution

- **Brooklyn has the most accidents (16,907)** — NYC's most populous borough
- Queens follows with 14,017 accidents
- **34% of accidents have Unknown borough** — a significant gap in NYPD reporting
- Staten Island has the fewest accidents (1,446)

### 7. Overall Impact

- Out of 74,881 accidents only 27,592 people were personally affected
- **63% of accidents resulted in property damage only** with no injuries or fatalities

---

## 💡 Recommendations

1. **Distracted driving campaigns** — target Driver Inattention as the leading preventable cause
2. **Cyclist protection** — bikes frequently appear as victims, warranting dedicated cycling infrastructure
3. **Summer safety initiatives** — July and August show peak injuries, warranting increased traffic enforcement
4. **Brooklyn and Queens focus** — highest accident volumes justify prioritized safety interventions
5. **Improve data collection** — 34% Unknown borough and 19,775 Unspecified causes highlight systemic reporting gaps
6. **COVID insight** — April's low accident count during lockdown demonstrates the direct impact of traffic volume on accident rates

---

## 🖥️ Dashboard Features

- 4 KPI cards — Total Accidents, Total Injured, Total Killed, Most Common Vehicle
- 6 interactive charts covering all 5 business questions
- 2 slicers — Accident Location Type and Borough
- Color scheme: Dark Navy + Red Alert for public safety theme

---

## 📁 File Structure

```
NYC_Accidents.xlsx
├── NYC Accidents 2020   → Raw + cleaned data (74,881 rows, 22 columns)
├── Analysis             → 5 Pivot Tables
├── Dashboard            → Interactive Dashboard with Slicers
└── Notes                → Data cleaning documentation
```

---

## ⚠️ Data Limitations

- Dataset covers January to August 2020 only — not a full year
- April 2020 data is significantly lower due to COVID-19 lockdowns
- 34% of accidents have Unknown borough due to incomplete NYPD reporting
- 26% of Contributing Factor Vehicle 1 entries are Unspecified
- Vehicle type entries required extensive standardization due to manual data entry inconsistencies

---

## 👤 About Me

I am an aspiring Data Analyst based in Dumaguete, Philippines, currently building my portfolio and developing skills in Excel, SQL, and Tableau.

📧 moncariaso@gmail.com
🔗 [\[Your LinkedIn URL\]](https://www.linkedin.com/in/symone-cariaso-0144741b5/)
🔗 [\[GitHub Profile URL\]](https://github.com/szaimone)

---

## 📌 Note

This project uses real NYPD collision data made publicly available through Maven Analytics. All analysis is for educational and portfolio purposes only.
