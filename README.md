# Cyclistic Bike-Share Analysis

## Project Overview

This project explores how **casual riders** and **annual members** use a bike-share service differently. It was completed as a portfolio case study based on the Google Data Analytics Professional Certificate.

The goal is to identify usage patterns that can help inform marketing strategies aimed at encouraging casual riders to become annual members.

- **Analysis period:** October 2025 – September 2026
- **Records analyzed:** 6,166,346
- **Project type:** End-to-end data analysis and business case study

> **Case-study context:** Cyclistic is the fictional bike-share company used in the case study. The underlying trip records come from Divvy, a real bike-share service in Chicago.

## Project Links

- [**Interactive Tableau Public Dashboard**](https://public.tableau.com/app/profile/adil.loan/viz/CyclisticBike-ShareAnalysis_17968353380250/CyclisticOverview)
- [**Kaggle Notebook – Python Analysis**](https://www.kaggle.com/code/adilloan/cyclistic-bike-share-analysis-python-tableau)
- [**GitHub Repository**](https://github.com/adilloan/cyclistic-bike-share-analysis)

![Cyclistic Dashboard](cyclistic_dashboard.png)

## Business Task

**How can Cyclistic use differences in casual and member riding behaviour to design marketing strategies that encourage casual riders to become annual members?**

The analysis examines:

- Ride volume and rider-category distribution
- Average ride duration
- Monthly and seasonal usage
- Weekday versus weekend behaviour
- Bike-type preferences

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Google BigQuery / SQL | Data cleaning, filtering, aggregation, and analysis |
| Python | Data analysis and visualisation |
| Pandas | Data manipulation and chunk-based CSV processing |
| NumPy | Numerical and date-related operations |
| Matplotlib | Data visualisation |
| Jupyter Notebook | Analysis and documentation |
| Tableau Public | Interactive dashboard |
| GitHub | Project documentation and version control |
| Kaggle | Notebook publication |

## Data Source, Preparation & License

The project uses publicly available, anonymized Divvy bike-share trip data.

- **Divvy System Data:** https://divvybikes.com/system-data
- **Original trip-data downloads:** https://divvy-tripdata.s3.amazonaws.com/index.html
- **Divvy Data License Agreement:** https://divvybikes.com/data-license-agreement

The analysis period covers October 2025 through September 2026. The monthly source files were combined and prepared for analysis. Data cleaning and filtering were performed in Google BigQuery, and the cleaned data was then used for further analysis in Python.

The final analysis dataset contains **6,166,346 records** and 13 fields, including trip identifiers, bike type, start and end timestamps, station details, geographic coordinates, and rider category.

The Divvy license allows the data to be accessed, analyzed, copied, and modified, but prohibits publishing or distributing it as a **stand-alone dataset**. It permits the data to be included as source material in non-commercial analyses, reports, or studies, subject to the agreement. The cleaned CSV is therefore not included in this repository or distributed separately.

## Methodology

The project follows a practical data-analysis workflow:

1. **Prepare:** Obtain the relevant monthly Divvy trip-data files and review their structure.
2. **Process:** Combine and clean the data using SQL in Google BigQuery.
3. **Analyze:** Explore differences between casual riders and members using SQL and Python.
4. **Visualize:** Create charts in Python and an interactive dashboard in Tableau Public.
5. **Share:** Document the methods, findings, and recommendations in this repository and the published notebook.

The Python notebook uses chunk-based CSV processing to handle the large dataset without loading the entire file into memory. Records with missing station information were retained where the trip data remained useful for the analysis.

## How to Reproduce the Analysis

The cleaned CSV is not bundled with this repository or attached as a downloadable dataset.

To reproduce the Python analysis:

1. Obtain the relevant monthly source files directly from the [Divvy System Data page](https://divvybikes.com/system-data).
2. Review and follow the [Divvy Data License Agreement](https://divvybikes.com/data-license-agreement).
3. Recreate the data preparation and cleaning steps described in this project.
4. Provide the resulting cleaned file to the notebook using the expected filename: `cyclistic_cleaned_2025_2026.csv`.
5. Open `Cyclistic_Analysis.ipynb` in Jupyter Notebook or JupyterLab, or use the published [Kaggle notebook](https://www.kaggle.com/code/adilloan/cyclistic-bike-share-analysis-python-tableau).

The notebook requires the prepared CSV to run the full analysis. The data file is not automatically supplied by this GitHub repository.

## Key Findings

1. **Rider distribution:** Casual riders account for **35.43%** of rides (2,184,772), while members account for **64.57%** (3,981,574).
2. **Ride duration:** Casual rides average **17.56 minutes**, compared with **11.92 minutes** for members. Casual rides are approximately **47% longer** on average.
3. **Weekend behaviour:** Casual riders show a stronger weekend usage pattern. Their average ride duration increases from **16.08 minutes on weekdays** to **20.03 minutes on weekends**.
4. **Seasonality:** Casual ride volume peaks in **July 2026**, while member ride volume peaks in **August 2026**. Both groups show lower activity during winter.
5. **Bike preference:** Electric bikes account for **75.08%** of casual rides, compared with **24.92%** for classic bikes.

## Business Recommendations

1. **Test weekend-focused campaigns:** Reach casual riders when weekend usage is relatively strong.
2. **Use seasonal timing:** Test membership promotions ahead of spring and summer, when riding activity increases.
3. **Communicate membership value:** Explain how annual membership may benefit frequent riders, using clear comparisons of membership plans and pricing.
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

- [**Superstore Kaggle Notebook**](https://www.kaggle.com/code/adilloan/superstore-sales-analysis-sql-business-insight)
- [**Superstore GitHub Repository**](https://github.com/adilloan/Retail-Sales-Analysis-BigQuery-Sheets)

## Limitations

This analysis describes observed trip behaviour. It does not establish why a rider chooses a casual ride or annual membership, and it does not prove that a particular marketing campaign will increase conversions. The recommendations should be tested and evaluated using actual membership sign-up data.

## Project Status

**Completed:** BigQuery/SQL analysis, Python analysis, Tableau Public dashboard, Kaggle notebook publication, and GitHub documentation.
