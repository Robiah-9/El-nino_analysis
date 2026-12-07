# Day 1 — Research Notes & Study Choices

**Project:** Nigeria Rainfall Analysis: El Niño and North–South Comparisons  
**Status:** Day 1 Complete (Study Design Locked)

---

## 1. Research Question

> **Does rainy-season rainfall in Nigeria behave differently during El Niño years, and is the North more exposed than the South?**

This is an **exploratory, observational analysis** comparing historical rainy-season rainfall totals and anomalies between **El Niño** and **Neutral** years across selected Northern and Southern Nigerian locations. It evaluates **associations**, not causal proof that El Niño directly caused observed rainfall changes.

---

## 2. Background Context: El Niño, ENSO, and NOAA ONI

- **ENSO (El Niño–Southern Oscillation):** A coupled ocean–atmosphere cycle in the tropical Pacific with three phases: **El Niño** (warm), **La Niña** (cool), and **Neutral**. Teleconnections from tropical Pacific heating can alter tropical Atlantic/West African Monsoon circulation and rainfall patterns.
- **Oceanic Niño Index (ONI):** NOAA Climate Prediction Center's (CPC) primary ENSO indicator. It is the **3-month running mean** of sea surface temperature (SST) anomalies in the **Niño 3.4 region** (`5°N–5°S, 120°W–170°W`) based on ERSST.v5 relative to centered 30-year base periods.
- **Official NOAA Episode Thresholds:**
  - **El Niño episode:** ONI ≥ `+0.5 °C` for **at least 5 consecutive overlapping 3-month seasons** (e.g., `JJA`, `JAS`, `ASO`, `SON`, `OND`).
  - **La Niña episode:** ONI ≤ `-0.5 °C` for **at least 5 consecutive overlapping 3-month seasons**.
  - **Neutral:** Periods not meeting El Niño or La Niña episode criteria.

---

## 3. Confirmed Study Choices

### 3.1 Study Period
- **`1981–2024` (44 complete years):** Full historical overlap between the **CHIRPS** rainfall archive (available from 1981 onward) and **NOAA ONI** (1950–present), avoiding partial current-year records.

### 3.2 Selected Locations (3 North, 3 South)

Point coordinates are chosen slightly inland where needed so gridded land-only CHIRPS pixels avoid coastal ocean masks.

| Region | Location | State | Approx. Lat (°N) | Approx. Lon (°E) | Agro-Ecological / Climatic Zone |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **North** | **Sokoto** | Sokoto | `13.01` | `5.25` | Sahel / Sudan Savanna (Northwest) |
| **North** | **Kano** | Kano | `12.00` | `8.52` | Sudan Savanna (North-Central) |
| **North** | **Maiduguri** | Borno | `11.83` | `13.15` | Sahel / Sudan Savanna (Northeast) |
| **South** | **Lagos (Ikeja)** | Lagos | `6.60` | `3.35` | Coastal / Rainforest (Southwest) |
| **South** | **Port Harcourt** | Rivers | `4.82` | `7.05` | Niger Delta / Rainforest (South-South) |
| **South** | **Enugu** | Enugu | `6.45` | `7.51` | Derived Savanna / Rainforest (Southeast) |

> **Scope Caveat:** Selecting three locations per region provides a clear, focused regional comparison, **not** a complete spatial representation of all Northern or Southern Nigeria.

### 3.3 Rainy-Season Windows (Applied Consistently Across 1981–2024)

| Region | Window | Months | Rationale |
| :--- | :--- | :--- | :--- |
| **North** | **JJAS** | June – September (4 months) | Captures the unimodal northern West African Monsoon core without dry-season months diluting seasonal totals. |
| **South** | **AMJJASO** | April – October (7 months) | Captures the longer southern wet season across both rainfall peaks and the August break. |

Because the North and South have very different baseline climatologies and season lengths, **rainfall anomalies** (absolute mm departures and `%` departures relative to each location's own `1981–2024` historical baseline) will be used alongside raw totals for fair North–South comparison.

### 3.4 ENSO-to-Rainy-Season Alignment Rule

Because ENSO events often span two calendar years (peaking in boreal winter `DJF`), each study year `t` (`1981–2024`) is classified using **concurrent rainy-season ONI** rather than assigning a whole year from a single month or winter peak:

1. Identify official NOAA **El Niño** and **La Niña** episodes from the CPC ONI table (5+ consecutive overlapping 3-month seasons at `≥ +0.5 °C` or `≤ -0.5 °C`).
2. Evaluate the core boreal-summer rainy-season overlapping ONI windows for year `t` (**`MJJ`, `JJA`, `JAS`, `ASO`**):
   - **El Niño:** At least 3 of the 4 overlapping seasons (`MJJ`, `JJA`, `JAS`, `ASO`) in year `t` fall within an official NOAA **El Niño** episode (`ONI ≥ +0.5 °C`).
   - **La Niña (Excluded from Neutral):** At least 3 of the 4 overlapping seasons fall within an official NOAA **La Niña** episode (`ONI ≤ -0.5 °C`). La Niña years are **excluded** from the Neutral comparison group so they do not confound the Neutral baseline.
   - **Neutral:** All remaining years where the rainy season is neither El Niño nor La Niña under the rule above.
3. *(Day 3 check)*: Once the raw NOAA ONI table is downloaded on Day 2, inspect borderline/transition years explicitly and document exact year counts per category.

---

## 4. Excluded Scope (One-Week Version)
- Machine learning / predictive modelling
- Crop yield analysis, agricultural vulnerability scoring, or climate-risk indices
- Satellite vegetation indices (NDVI/EVI), large-scale gridded spatial modelling, dashboards, or deployment

