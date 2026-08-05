# NYC 311 Noise Complaint Analysis

## Project Overview

This project analyzes NYC 311 service request data with a primary focus on noise complaints. It builds visual insights on when noise complaints occur, where they are concentrated, and how patterns vary by time and borough.

The notebook workflow is organized into three stages:

1. Data collection from NYC Open Data
2. Cleaning and feature engineering
3. Noise-focused visualization and storytelling

## Current Project Files

### Notebooks

- `notebooks/fetch_data.ipynb`: Pulls NYC 311 request data from NYC Open Data and exports raw files.
- `notebooks/data_preprocessing.ipynb`: Cleans data, engineers temporal/geographic features, and prepares analysis-ready records.
- `notebooks/main.ipynb`: Builds final noise-focused visualizations and dashboard-ready outputs.

### Data Assets

- `data/raw/311_requests.csv`: Raw exported request records.
- `data/raw/nyc_311_data.csv`: Incremental raw pull generated during API fetch.
- `data/processed/311_requests_cleaned.csv`: Cleaned dataset used for noise complaint analysis.
- `data/processed/complaint_category_map.json`: Complaint type to broad category mapping used in preprocessing.

## Recommended Workflow

Run the notebooks in this order:

1. `fetch_data.ipynb`
2. `data_preprocessing.ipynb`
3. `main.ipynb`

from the `notebooks/` folder.

## Reference Notes

- Central references are documented in `references/README.md`.
- Data source and API details are documented in `references/data_sources.md`.
- Python dependency references are documented in `references/dependencies.md`.

## Tableau Live Dashboard

- Live noise dashboard: https://public.tableau.com/shared/87F6XQ3B9?:display_count=n&:origin=viz_share_link

## Analysis Focus

- Temporal patterns in noise complaints (hour, day, season)
- Borough-level differences in noise complaint volume
- Peak-period noise behavior for storytelling and dashboard reporting

## Data Dictionary Snapshot

The core files include fields such as:

- `unique_key`, `created_date`, `closed_date`
- `agency`, `agency_name`
- `complaint_type`, `descriptor`, `complaint_category`
- `incident_zip`, `city`, `borough`
- `latitude`, `longitude`

## Project Structure

- `notebooks/`: Analysis and pipeline notebooks
- `data/raw/`: Source and fetched raw data
- `data/processed/`: Cleaned outputs and derived exports
- `references/`: Project references and metadata
