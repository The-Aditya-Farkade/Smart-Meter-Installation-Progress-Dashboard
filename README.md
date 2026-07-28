# Smart-Meter-Installation-Progress-Dashboard
An interactive Power BI analytics dashboard designed to monitor, track, and analyze smart meter installation progress across divisions, subdivisions, and sections within Amravati District.

![Dashboard Preview](https://github.com/The-Aditya-Farkade/Smart-Meter-Installation-Progress-Dashboard/blob/main/Final%20Dashboard.png) 

---

## 📌 Project Overview

This dashboard provides end-to-end visibility into smart meter deployment performance across various categories—including meter replacements, solar integrations, new connections, and reconnections. It enables field operations leads and data teams to audit rollout velocity, track category-wise metrics, and drill down to granular consumer-level records.

---

## 🚀 Key Features

* **KPI Executive Banner:** Quick high-level view of overall rollout counts:
  * **Total Installations:** ~187.9K
  * **Replacements:** ~138.4K
  * **Solar Connections:** ~24.7K
  * **New Connections:** ~23.9K
  * **Reconnections:** ~789
* **Division-Level Analysis:** Bar visual comparing progress across key administrative divisions (*Amravati Urban, Achalpur, Amravati Construction, Morshi*).
* **Top 10 Subdivisions Ranking:** Horizontal bar breakdown identifying top-performing subdivisions by total volume.
* **Category Breakdown:** Donut chart visualization segmenting installations across connection types (`PN33`, `PMSolar`, `NSC`, `PDRC`).
* **Consumer-Level Audit Table:** Detail-level grid mapping installation dates, sections, connection categories, consumer details, and assigned meter serial numbers.
* **Interactive Consumer Search:** Real-time search filter allowing instant lookup by consumer name.

---

## 🛠️ Tech Stack & Tools

* **Business Intelligence:** Power BI Desktop / Power BI Service
* **Data Processing & ETL:** Power Query / SQL
* **Visuals & Layout:** Custom UI theme with KPI Cards, Slicers, and Drill-down Tables

---

## 📂 Repository Structure

```text
├── dashboard/
│   └── Amravati_Smart_Meter_Progress.pbix  # Power BI source file
├── assets/
│   └── dashboard.png                       # Screenshot previews
└── README.md                               # Project documentation
