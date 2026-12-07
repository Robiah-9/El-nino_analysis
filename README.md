# Nigeria Rainfall Analysis: El Niño and North–South Comparisons

An exploratory 7-day data analysis examining whether rainy-season rainfall in Nigeria behaves differently during **El Niño** years compared to **Neutral** years, and whether selected **Northern** locations show stronger, weaker, or mixed anomalies relative to selected **Southern** locations (`1981–2024`).

---

## Research Question

> **Does rainy-season rainfall in Nigeria behave differently during El Niño years, and is the North more exposed than the South?**

*(Exploratory association study — does not claim causal proof.)*

---

## Study Design Summary

- **Study Period:** `1981–2024` (44 years)
- **Locations:**
  - **North (`JJAS`, Jun–Sep):** Sokoto (`13.01°N, 5.25°E`), Kano (`12.00°N, 8.52°E`), Maiduguri (`11.83°N, 13.15°E`)
  - **South (`AMJJASO`, Apr–Oct):** Lagos/Ikeja (`6.60°N, 3.35°E`), Port Harcourt (`4.82°N, 7.05°E`), Enugu (`6.45°N, 7.51°E`)
- **Data Sources:**
  - **Rainfall:** CHIRPS (Climate Hazards Group InfraRed Precipitation with Station data)
  - **ENSO Index:** NOAA Climate Prediction Center Oceanic Niño Index (ONI)
- **ENSO Alignment Rule:** Concurrent rainy-season ONI (`MJJ`, `JJA`, `JAS`, `ASO`) aligned to official NOAA episodes; **La Niña** years are excluded from the **Neutral** baseline.

See [docs/day1_research_notes.md](docs/day1_research_notes.md) for full Day 1 methodology notes.

---

## Project Structure

```text
El-nino_analysis/
├── data/
│   ├── raw/            # Unmodified CHIRPS & NOAA ONI downloads (Day 2)
│   └── processed/      # Cleaned, analysis-ready seasonal table (Day 3)
├── docs/               # Day-by-day research notes and findings
├── notebooks/          # Reproducible analysis notebook(s)
├── visuals/            # Exported charts (Days 4–7)
├── .gitignore
└── README.md
```

---

## 7-Day Work Plan Tracker

- [x] **Day 1:** Research context (ENSO/ONI), study question, 6 locations, seasonal windows, and alignment rule ([notes](docs/day1_research_notes.md))
- [ ] **Day 2:** Download CHIRPS rainfall and NOAA ONI datasets; document sources and date coverage
- [ ] **Day 3:** Clean data, check missingness/duplicates, align seasons & ENSO categories, build analysis-ready table
- [ ] **Day 4:** Exploratory baseline rainfall statistics and time-series plots
- [ ] **Day 5:** Compare El Niño vs. Neutral seasons; compute differences and anomalies
- [ ] **Day 6:** North vs. South comparison, interpretation, and limitations check
- [ ] **Day 7:** Finalize visuals, summary findings, notebook, and README

