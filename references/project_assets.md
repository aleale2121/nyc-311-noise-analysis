# Project Assets and File Flow

## Notebook Flow

1. `notebooks/fetch_data.ipynb`
2. `notebooks/data_preprocessing.ipynb`
3. `notebooks/main.ipynb`

## Input/Output Mapping

- `notebooks/fetch_data.ipynb`
  - Reads: NYC Open Data API (`erm2-nwe9`)
  - Writes: `data/raw/nyc_311_data.csv`, `data/raw/311_requests.csv`, `data/raw/311_requests.xlsx`

- `notebooks/data_preprocessing.ipynb`
  - Reads: `data/raw/311_requests.csv`, `data/processed/complaint_category_map.json`
  - Writes: `data/processed/311_requests_cleaned.csv`

- `notebooks/main.ipynb`
  - Reads: `data/processed/311_requests_cleaned.csv`
  - Writes (tableau exports):
    - `data/processed/tableau_geo_points.csv`
    - `data/processed/tableau_geo_aggregated.csv`
    - `data/processed/tableau_monthly_trends.csv`
    - `data/processed/tableau_agency_treemap.csv`
    - `data/processed/tableau_borough_category.csv`
