# Data Sources

## Primary Dataset

- NYC Open Data: 311 Service Requests from 2010 to Present
- Socrata Dataset ID: `erm2-nwe9`
- Base Domain: `https://data.cityofnewyork.us`
- API docs: `https://dev.socrata.com/foundry/data.cityofnewyork.us/erm2-nwe9`

## Query Context Used in Notebook

The fetch notebook filters records for 2025 using a `created_date` range in the Socrata query.

## Important Notes

- API responses can change as new records arrive or source corrections are applied.
- Re-running extraction may produce slightly different counts.
