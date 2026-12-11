# Cyclistic Bike-Share Analysis

## Project Overview

This project analyzes Cyclistic bike-share trips to understand how **casual riders** and **annual members** use the service differently. The business objective is to identify behavioural patterns that can inform experiments to convert more casual riders into annual members.

**Analysis period:** October 2025 – September 2026  
**Records analyzed:** 6,166,346

## Project Links

- [**View the Interactive Tableau Public Dashboard**](https://public.tableau.com/app/profile/adil.loan/viz/CyclisticBike-ShareAnalysis_17968353380250/CyclisticOverview)
- [**Explore the Kaggle Notebook**](https://www.kaggle.com/code/adilloan/cyclistic-bike-share-analysis-python-tableau)
- [**View the GitHub Repository**](https://github.com/adilloan/cyclistic-bike-share-analysis)

![Cyclistic Dashboard](cyclistic_dashboard.png)

## Business Task

How can Cyclistic use differences in casual and member riding behaviour to design marketing strategies that encourage casual riders to become annual members?

The analysis focuses on:
- Ride volume and rider-category distribution
- Average ride duration
- Monthly and seasonal usage
- Weekday versus weekend behaviour
- Bike-type preferences

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Google BigQuery / SQL | Data cleaning, filtering, aggregation, and analysis |
| Python | Additional analysis and visualisation |
| Pandas | Chunk-based processing of the large CSV |
| NumPy | Date and numerical operations |
| Matplotlib | Charts |
| Jupyter Notebook | Reproducible analysis and documentation |
| Tableau Public | Interactive dashboard |
| GitHub | Version control and project publication |

## Dataset & Methodology

The analysis uses a cleaned and combined trip dataset covering October 2025 through September 2026.

- **Total records:** 6,166,346
- **Rider categories:** Casual and Member
- **Fields:** Trip identifiers, bike type, start/end timestamps, station details, geographic coordinates, and rider category.
- The original data cleaning and filtering were performed in Google BigQuery before exporting the cleaned CSV for Python analysis.
- The Python notebook uses chunked CSV processing to avoid loading the entire dataset into memory.
- Records with missing station information were retained because they still contained useful ride information.

## Data Source & License

This project was completed as part of the Google Data Analytics Professional Certificate's Cyclistic case study.

The analysis uses real-world Divvy bike-share trip data.

- **Original Data Source:** https://divvybikes.com/system-data
- **Data License:** https://divvybikes.com/data-license-agreement

The original data was cleaned, combined, and analysed using Python.

The cleaned CSV is not included in this repository. Anyone wishing to reproduce the analysis must obtain the original data directly from Divvy and prepare it according to the applicable license.

**Note:** Cyclistic is a fictional company used in the case study; Divvy is the real-world bike-share data source.


### Running the notebook

Open `Cyclistic_Analysis.ipynb` in Jupyter Notebook or JupyterLab.

The notebook expects the cleaned CSV named:

`cyclistic_cleaned_2025_2026.csv`

Place the CSV in the notebook's working directory, in your Downloads folder, or in a Kaggle input dataset. The notebook searches these locations automatically. If it is stored elsewhere, set `DATA_FILE` in the data-loading cell to its full path.

The raw cleaned CSV is not included in this repository because of its large file size. You must have access to the CSV to run the full analysis from beginning to end.

## Key Findings

1. **Rider distribution:** Casual riders account for **35.43%** of rides (2,184,772), while members account for **64.57%** (3,981,574).
2. **Ride duration:** Casual rides average **17.56 minutes**, compared with **11.92 minutes** for members. Casual rides are approximately **47% longer** on average.
3. **Weekend behaviour:** Casual riders show a stronger weekend usage pattern. Their average ride duration increases from **16.08 minutes on weekdays** to **20.03 minutes on weekends**.
4. **Seasonality:** Casual ride volume peaks in **July 2026**, while member ride volume peaks in **August 2026**. Both groups have lower activity during winter.
5. **Bike preference:** Electric bikes account for **75.08%** of casual rides, compared with **24.92%** for classic bikes.

## Business Recommendations

1. **Test weekend-focused campaigns:** Reach casual riders when weekend usage is relatively strong.
2. **Use seasonal timing:** Test membership promotions ahead of the spring and summer periods when riding activity increases.
3. **Communicate membership value:** Explain how annual membership may benefit people who ride frequently, using clear comparisons of membership plans and pricing.
4. **Tailor bike-related messaging:** Highlight electric-bike availability and benefits in campaigns aimed at casual riders.
5. **Measure actual conversion:** Track sign-ups and campaign conversion rates rather than assuming that riding patterns alone explain membership decisions.

## Project Files

- `Cyclistic_Analysis.ipynb` – Python analysis, visualisations, and methodology.
- `cyclistic_dashboard.png` – Tableau dashboard preview.
- `cyclistic_dashboard_data.csv` – Dashboard data export.
- `README.md` – Project overview and documentation.

## Other Portfolio Project

### Superstore Sales Analysis

A retail sales analysis project using SQL and Google Sheets to explore sales performance and generate business insights.

- [**Explore the Superstore Kaggle Notebook**](https://www.kaggle.com/code/adilloan/superstore-sales-analysis-sql-business-insight)
- [**View the Superstore GitHub Repository**](https://github.com/adilloan/Retail-Sales-Analysis-BigQuery-Sheets)

## Limitations

The analysis describes observed trip behaviour. It does not establish why a rider chooses a casual ride or annual membership, and it does not prove that a particular marketing campaign will increase conversions. Recommendations should be tested and evaluated using actual membership sign-up data.

## Project Status

**Completed:** BigQuery/SQL analysis, Python analysis, Tableau Public dashboard, Kaggle publication, and GitHub documentation.
