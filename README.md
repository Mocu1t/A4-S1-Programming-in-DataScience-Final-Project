# Consumer complaints against US banks and lenders — a KDD analysis of the CFPB Consumer Complaint Database

Final project — *Programming for Data Science* (ESILV, A4 S7).

**Team:** Mathias COUDER (team head) · Carl-Edouard AUDUSSEAU · Aurélien PAYEN · Barthélemi STOLTZ

**Repository:** https://github.com/Mocu1t/A4-S1-Programming-in-DataScience-Final-Project

## What this project does

The [CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/) publishes every
complaint that US consumers file against banks, lenders, debt collectors and credit bureaus: **17 million complaints from
December 2011 to August 2026**, each with a date (temporal dimension), a state and ZIP code (spatial dimension) and many
descriptive fields (product, issue, company, company response, free-text narrative).

Following the KDD process (selection → pre-processing → transformation → data mining → interpretation), the notebook answers four questions:

| # | Query | Technique | Main result |
|---|---|---|---|
| 1 | Which companies receive the most complaints, and how well do they answer? | Grouping / aggregation | The 3 credit bureaus receive 78 % of complaints; relief rate ranges from 61 % (TransUnion) to 11 % (Experian) |
| 2 | What do consumers write about? | Text mining: TF-IDF + NMF topic model on 66,000 narratives | Mortgage and debt-collection stories faded; credit-reporting disputes and copy-pasted legal "template letters" took over (25 % of narratives in 2022) |
| 3 | How many complaints next year? | Forecasting: seasonal naive vs Holt-Winters vs SARIMA, STL spike detection | SARIMA wins (MAPE 4.9 % on 12 hidden months); ≈ 10 M complaints forecast for Aug 2026–Jul 2027; Equifax-breach spike in Sept 2017 |
| 4 | Where do complaints come from? | Spatial: rate per 100k residents (Census join), K-means on state profiles, weighted DBSCAN on ZIP centroids | 22× gap between states (Georgia 3,819 per 100k vs Vermont 173); 47 metro hotspots hold 74 % of complaints |

All results are gathered in a **Dash dashboard** (one tab per query, product and year selectors).

## Repository content

```
├── Couder_notebook.ipynb          # the whole project (functions + main() + interpretation), executed with outputs
├── outputs/
│   ├── Couder_dashboard.html      # static export of the dashboard (open in a browser, works offline)
│   └── dashboard_live_screenshot.png  # screenshot of the running Dash server
├── data/
│   ├── external/                  # US Census files (population by state, state / ZIP / metro centroids)
│   ├── processed/                 # result tables written by the notebook (CSV)
│   └── raw/                       # complaints.parquet (~1 GB) — downloaded by the notebook, not versioned
├── Couder_slides.pptx / .pdf      # presentation slides (PDF = deliverable)
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Couder_notebook.ipynb      # then "Run all"
```

* The first run downloads the complaint file (~1 GB) into `data/raw/`. Loading 17 M rows takes about 10 s and the whole
  pipeline about 2–3 minutes on a laptop (a few GB of RAM).
* At the end, `main()` starts the dashboard at <http://127.0.0.1:8050/> and writes `outputs/Couder_dashboard.html`.
  To run everything without starting the server (e.g. automatic execution), set the environment variable `RUN_DASHBOARD=0`.

## Data sources

| Data | Source | Licence |
|---|---|---|
| Complaints | CFPB bulk export `complaints.csv.zip`, read through the Parquet mirror [`vivekkopthsd/cfpb-consumer-complaints`](https://huggingface.co/datasets/vivekkopthsd/cfpb-consumer-complaints) (export of 2026-08-11, 17,021,062 rows, SHA-256 `6e0a76be…8067d`). The official server refuses scripted downloads (HTTP 403). | Public domain |
| Population by state, 2010–2024 | US Census Bureau, Population Estimates Program (`nst-est2020-alldata.csv`, `NST-EST2024-ALLDATA.csv`) | Public domain |
| Centroids | US Census Bureau: 2020 centers of population by state, 2023 Gazetteer files for ZIP Code Tabulation Areas and Core-Based Statistical Areas | Public domain |

## Code organisation

Every step is a documented function (`# Function / # Input / # Output` header, commented lines), grouped by KDD step:
download (`get_data`), loading and exploration (`load_complaints`, `summarize_dataset`, `explore_dataset`), pre-processing
(`preprocess_complaints`, `harmonize_product`, Census loaders), the four queries, plotting functions, and the dashboard
(`build_dashboard`, `export_dashboard_html`, `launch_dashboard`). A single `main()` function at the end calls them all.
