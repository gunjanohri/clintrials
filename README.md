# Clinical Trials Analysis (Notebook)

Exploratory analysis of industry-sponsored clinical trials from ClinicalTrials.gov, built in a Jupyter notebook with pandas, Matplotlib and Plotly. This notebook was the starting point for the [Industry-Sponsored Clinical Trials Landscape dashboard](https://github.com/gunjanohri/clinical-trials-landscape-dashboard).

## Questions answered

1. How do trials split across drugs, biologics, gene therapies and combination products?
2. Which disease areas and conditions are most common?
3. How have trial starts changed by year?
4. How long do trials take from start to completion, by year, disease and phase?
5. Which countries run the most trials, and how has that changed over time?
6. Which sponsors are most active?

## Data cleaning steps

- Removed terminated, withdrawn, suspended and unavailable studies
- Kept industry-funded studies only (dropped NIH, other government, network, individual and unknown funders)
- Kept drug, biological, genetic and combination-product interventions; dropped device, behavioral, procedural, radiation and other interventions
- Dropped rows missing phase, intervention, condition, funder type or study type
- Excluded healthy-volunteer-only studies and merged duplicate condition names
- Derived start year, completion year, trial duration and country (from the last listed location)

## Outputs

- Trial counts by year for the top five countries
- Distribution of trial durations, and duration by completion year and by phase
- Intervention mix and phase mix by start year
- Top 10 conditions, overall and for 2015 to 2025
- A prototype Dash app for interactive viewing

## Run it

Download the ClinicalTrials.gov CSV export as `ctg-studies.csv` into this folder, then open `Clintrials.ipynb` in Jupyter.

Libraries: pandas, matplotlib, plotly, dash
