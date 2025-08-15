# UK Electrical Grid Generation Trends (2008–2022)

## 📌 Project Description
An exploratory data analysis of the UK’s electricity generation mix from 2008 to 2022 using **Excel pivot tables and charts**.  
The focus is on identifying long-term trends, seasonal patterns, and the transition from fossil fuels toward renewable energy sources.

---

## 📂 Data Source

**Dataset:** [Electrical Grid Half Hourly (UK) – Kaggle](https://www.kaggle.com/datasets/thedevastator/gb-electrical-grid-half-hourly-data-2008-present?utm_source=chatgpt.com)  

This dataset contains half-hourly generation and interconnector flow data for the UK, covering multiple generation sources and embedded renewables.

---

## 📑 Columns Overview

| Column | Description |
|--------|-------------|
| **ELEXM_SETTLEMENT_DATE** | Settlement date for electricity trading |
| **ELEXM_SETTLEMENT_PERIOD** | Half-hour period index |
| **ELEXM_utc**, **ELEXM_localtime** | UTC and local timestamps |
| **POWER_ELEXM_WIND_MW** | Wind power generation (MW) |
| **POWER_ELEXM_COAL_MW** | Coal-fired generation (MW) |
| **POWER_ELEXM_CCGT_MW** | Combined Cycle Gas Turbine generation (MW) |
| **POWER_ELEXM_NUCLEAR_MW** | Nuclear power generation (MW) |
| **POWER_ELEXM_OIL_MW**, **POWER_ELEXM_PS_MW**, **POWER_ELEXM_NPSHYD_MW**, etc. | Other generation sources |
| **POWER_NGEM_*** | Interconnector flows and embedded solar/wind |

---

## 📊 Analysis Overview

The analysis focuses on **four major generation sources** — **wind, coal, nuclear, and CCGT** — plus trends in fossil fuel decline.

Pivot tables were used to calculate **annual averages** and identify **daily & seasonal patterns**.

---

### 1️⃣ Wind Power
- **2008:** ~406 MW → **2022:** ~6,880 MW  
- Significant growth after 2010, reflecting strong investment in UK wind infrastructure.  
- **Seasonal pattern:** Higher in winter, lower in summer (natural wind variation).  
- **Insight:** Clear shift toward renewables as a major part of the UK grid.

---

### 2️⃣ Coal Power
- **2008:** ~17,949 MW → **2022:** ~451 MW  
- Represents an almost complete phase-out of coal generation in the UK.  
- Driven by **climate policies**, **carbon pricing**, and the rise of cleaner alternatives.

---

### 3️⃣ Nuclear Power
- Stable base load between **~5,000–7,500 MW** over the period.  
- Acts as a **low-carbon, reliable supply source** for the grid.

---

### 4️⃣ CCGT (Combined Cycle Gas Turbine)
- **2008:** ~15,591 MW → **Peak 2010:** ~17,925 MW → **2022:** ~12,723 MW  
- Still the largest fossil contributor, providing **flexible backup** for renewables.

---

### 5️⃣ Fossil Fuel Decline (Coal, Oil, CCGT)
- **Coal:** Declined from ~17.9 GW (2008) to ~0.45 GW (2022).  
- **Oil:** Almost negligible after 2012.  
- **CCGT:** Reduced from ~17.9 GW (2010 peak) to ~12.7 GW (2022).  
- **Conclusion:** UK is rapidly moving away from coal & oil; gas remains but is trending downward.

---

## 📌 Key Takeaways
- **Renewable Surge:** Wind is now a major power source, growing more than 16x since 2008.  
- **Coal Phase-Out:** UK has nearly eliminated coal from its grid.  
- **Stable Nuclear Role:** Remains a consistent low-carbon base load.  
- **Seasonality:** Wind and solar show strong natural seasonal patterns.  
- **Energy Transition:** Data shows a clear national shift toward low-carbon and renewable sources.

---

## 📈 Potential Further Analysis
1. **Daily & Monthly Patterns** – Identify peak/off-peak generation for each source.  
2. **Demand vs Supply** – Compare generation patterns with consumption trends.  
3. **Interconnector Analysis** – Study power imports/exports and their seasonal changes.

---

## 🛠 Tools Used
- **Microsoft Excel** – Pivot tables, charts, and trend analysis.

---

## 📅 Timeline
- **Phase 1:** Excel-based exploration (current)  
- **Phase 2:** Transition to Python (Jupyter) for deeper statistical analysis and automation.
