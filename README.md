# Cyclistic Bike-Share Analysis

## Project Overview

This project analyzes Cyclistic bike-share trips to understand how **casual riders** and **annual members** use the service differently. The business objective is to identify behavioural patterns that can inform experiments to convert more casual riders into annual members.

**Analysis period:** October 2025 – September 2026  
**Records analyzed:** 6,166,346

## Interactive Dashboard

[**View the Cyclistic Tableau Public Dashboard**](https://public.tableau.com/app/profile/adil.loan/viz/CyclisticBike-ShareAnalysis_17968353380250/CyclisticOverview)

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

### Running the notebook

Open `Cyclistic_Analysis.ipynb` in Jupyter Notebook or Kaggle.

The notebook expects the cleaned CSV named:

`cyclistic_cleaned_2025_2026.csv`

Place the CSV in the notebook's working directory, in your Downloads folder, or in a Kaggle input dataset. The notebook searches these locations automatically. If it is stored elsewhere, set `DATA_FILE` in the data-loading cell to its full path.

The raw cleaned CSV is not included in this repository because of its large file size. You must have access to the CSV to run the full analysis from beginning to end.

## Key Findings

1. Casual riders account for **35.43%** of total rides.
2. Member riders account for **64.57%** of total rides.
3. Casual rides average **17.56 minutes**, compared with **11.92 minutes** for members.
4. Casual riders show stronger weekend usage patterns.
5. Casual riding activity peaks in July, while member activity peaks in August.
6. Electric bikes account for **75.08%** of casual rides.

## Business Recommendations

1. **Test weekend-focused campaigns:** Reach casual riders when weekend usage is relatively strong.
2. **Use seasonal timing:** Test membership promotions ahead of periods when casual riding activity increases.
3. **Communicate membership value:** Explain how annual membership may benefit people who ride frequently.
4. **Tailor bike-related messaging:** Use observed bike-type preferences to make campaign messaging more relevant.
5. **Measure actual conversion:** Track sign-ups and campaign conversion rates rather than assuming that riding patterns alone explain membership decisions.

## Project Files

- `Cyclistic_Analysis.ipynb` – Python analysis, visualisations, and methodology.
- `cyclistic_dashboard.png` – Tableau dashboard preview.
- `cyclistic_dashboard_data.csv` – Dashboard data export.
- `README.md` – Project overview and documentation.

## Limitations

The analysis describes observed trip behaviour. It does not establish why a rider chooses a casual ride or annual membership, and it does not prove that a particular marketing campaign will increase conversions. Recommendations should be tested and evaluated using actual membership sign-up data.

## Project Status

**Completed:** BigQuery/SQL analysis, Python analysis, Tableau Public dashboard, and GitHub documentation.
