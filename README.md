# AgriWatch — Kaduna Agricultural Drought Monitor

An interactive dashboard that maps **agricultural drought on cropland in Kaduna State, Nigeria**, using
satellite data processed in Google Earth Engine and served with Streamlit.

**Live dashboard:** <https://agri-watch-4jbr8j9bwzdbydmeok2baz.streamlit.app>

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Method](#method)
- [Data sources](#data-sources)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Updating for a new season](#updating-for-a-new-season)
- [Deployment](#deployment)
- [Limitations](#limitations)
- [Author](#author)
- [Acknowledgements](#acknowledgements)

---

## Overview

Most farming in Kaduna State is rain-fed, so a poor rainy season can quickly hit crop production.
AgriWatch answers three questions for the **May–October 2025** growing season:

1. **How much** of Kaduna's cropland was in drought?
2. **Where** was it worst, across the 23 Local Government Areas (LGAs)?
3. **How unusual** was the season compared with 2001–2025?

The project grew out of an earlier static research poster on vegetation indices in Kaduna South
Senatorial Zone. It was taken further into a statewide, interactive dashboard that anyone can open
in a browser without GIS software.

## Features

| Feature | Description |
|---|---|
| **Area selector** | Choose *All Kaduna* or any of the 23 LGAs. The map zooms in and all figures update. |
| **Summary cards** | % of cropland in drought, cropland area affected (km²), and LGAs in drought (or, for one LGA, its average drought class and rank). |
| **Interactive map** | Switch between four layers: **Drought**, **Rainfall**, **NDVI** and **NDMI** anomalies. Hover an LGA for its figures. |
| **LGA ranking** | Top 10 LGAs by share of cropland in moderate-or-worse drought. |
| **25-year trend** | State drought index for every season from 2001 to 2025, showing where 2025 ranks. |
| **Donut chart** | How cropland is split across the five drought classes. |
| **LGA table** | All 23 LGAs, sortable, downloadable as CSV. |
| **Light / dark mode** | Toggle in the header. |

## Method

All analysis runs in **Google Earth Engine** (script: `agri_watch_kaduna.js`).

1. **Study area and mask.** Kaduna State and its 23 LGAs (FAO GAUL). Analysis is limited to
   cropland (ESA WorldCover class 40).
2. **Indicators**, computed for the May–October season of every year from 2001 to 2025:
   - **Rainfall:** seasonal total from CHIRPS.
   - **NDVI** (vegetation greenness) and **NDMI** (canopy moisture) from MODIS Terra MOD09A1,
     cloud-masked with the StateQA band and reduced to a seasonal median.
3. **Standardized anomalies.** Each indicator is converted to a z-score against the 2001–2025
   baseline for the same season:

   ```
   z = (value − baseline mean) / baseline standard deviation
   ```

4. **Composite Drought Index (CDI).** A weighted sum, re-standardized against the baseline:

   ```
   CDI = 0.4 × z_rain + 0.3 × z_NDVI + 0.3 × z_NDMI
   ```

5. **Classification.**

   | Class | CDI |
   |---|---|
   | Normal | > −0.5 |
   | Mild | −0.5 to −1.0 |
   | Moderate | −1.0 to −1.5 |
   | Severe | −1.5 to −2.0 |
   | Extreme | ≤ −2.0 |

   "In drought" means **moderate or worse**. An LGA counts as *in drought* when 25% or more of its
   cropland is in drought.

6. **Zonal statistics** per LGA (cropland area in each class, mean CDI) and a state trend table,
   exported with the map layers.

## Data sources

| Dataset | Provider | Use | Resolution |
|---|---|---|---|
| CHIRPS Pentad | UCSB Climate Hazards Center | Rainfall | ~5.5 km |
| MOD09A1 v6.1 | NASA (MODIS Terra) | NDVI, NDMI | 500 m, 8-day |
| WorldCover 2021 v200 | ESA | Cropland mask | 10 m |
| GAUL 2015 | FAO | State and LGA boundaries | Vector |
| World Light / Dark Gray Canvas | Esri | Basemap | Tiles |

## Tech stack

| Stage | Tools |
|---|---|
| Analysis | Google Earth Engine (JavaScript) |
| Data preparation | Python 3.11, rasterio, NumPy, pandas, Pillow |
| Dashboard | Streamlit, Folium (streamlit-folium), Plotly |
| Version control and hosting | Git, GitHub, Streamlit Community Cloud |

## Project structure

```
agri-watch/
├── app.py                    # Streamlit dashboard
├── prepare_data.py           # Converts GEE exports into web-ready files
├── data/
│   ├── raw/                  # GEE exports (not committed)
│   └── web/                  # Prepared files the app reads (committed)
├── .streamlit/
│   └── config.toml           # Base theme
├── requirements.txt          # Dashboard dependencies
├── requirements-prep.txt     # Extra dependencies for prepare_data.py
└── README.md
```

## Getting started

### Prerequisites

- [Miniconda](https://docs.conda.io/en/latest/miniconda.html) (or Anaconda)
- A Google Earth Engine account (only to re-run the analysis)

### 1. Clone and set up the environment

```bash
git clone https://github.com/<your-username>/agri-watch.git
cd agri-watch

conda create -n agriwatch python=3.11 -y
conda activate agriwatch
conda install -c conda-forge rasterio -y
pip install -r requirements.txt -r requirements-prep.txt
```

### 2. Run the dashboard

The prepared data is already in `data/web/`, so you can start the app straight away:

```bash
streamlit run app.py
```

It opens at <http://localhost:8501>.

## Updating for a new season

1. Open the analysis script `agri_watch_kaduna.js` in the [Earth Engine Code Editor](https://code.earthengine.google.com/).
2. Set `TARGET_YEAR` (and `BASE_END` if you extend the baseline) in the `CONFIG` block, then **Run**.
3. In the **Tasks** tab, run the 7 tasks starting with `web_`. They save to the Drive folder
   `AGRI_Watch_Kaduna_web`.
4. Download these files into `data/raw/`:
   `drought_class.tif`, `rain_anomaly.tif`, `ndvi_anomaly.tif`, `ndmi_anomaly.tif`,
   `lga_stats.csv`, `state_trend.csv`, `lga_boundaries.geojson`
5. Prepare the web files and check the output for warnings:

   ```bash
   python prepare_data.py
   ```

6. Commit and push the updated `data/web/` folder. The live dashboard updates automatically.

## Deployment

The dashboard is hosted on **Streamlit Community Cloud**:

1. Push the repository to GitHub (including `data/web/`).
2. On [share.streamlit.io](https://share.streamlit.io), choose **Create app** → this repository,
   branch `main`, main file `app.py`.
3. Under **Advanced settings**, set Python to **3.11**, then **Deploy**.

> Streamlit is pinned to `1.67.0` in `requirements.txt` because the custom light/dark styling
> depends on that version's page structure. Test the styling before upgrading.

## Limitations

- **Resolution:** vegetation data is ~500 m and rainfall ~5.5 km. The dashboard shows drought at
  LGA and state level, not for individual farms.
- **Baseline length:** 25 years (2001–2025), shorter than the 30-year standard climate baseline,
  because MODIS data starts in 2000.
- **Static cropland mask:** WorldCover 2021 is used for every year and may miss small or changing fields.
- **Not validated against field data:** results are an early signal and should be checked against
  ground reports (for example FEWS NET or state agriculture reports) before operational use.
- **Sensor continuity:** NASA is ending MODIS Terra data collection. Future seasons may need VIIRS.

## Author

**Makinde Daniel**

## Acknowledgements

- Funk, C. et al. (2015). *The climate hazards infrared precipitation with stations — a new
  environmental record for monitoring extremes.* Scientific Data 2, 150066. (CHIRPS)
- Vermote, E. (2021). *MODIS/Terra Surface Reflectance 8-Day L3 Global 500m SIN Grid V061.*
  NASA EOSDIS Land Processes DAAC.
- Zanaga, D. et al. (2022). *ESA WorldCover 10 m 2021 v200.*
- FAO (2015). *Global Administrative Unit Layers (GAUL).*
- Google Earth Engine, for free access to the data and processing.
