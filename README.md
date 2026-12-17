# Impact of COVID-19 Lockdown on Air Quality in India

Exploratory analysis of AQI and pollutant data across 26 Indian cities (2015-2020), measuring how air quality changed before, during and after the 2020 lockdown.

**[View Live Report](https://ompatil05.github.io/covid-air-quality-india/)**

## Problem Statement

India's cities regularly record some of the world's worst air quality. The 2020 COVID-19 lockdown sharply reduced traffic, construction and industrial activity. This project asks:

- How did AQI and PM2.5 change across the pre-lockdown, lockdown and post-lockdown periods?
- Which cities improved the most?
- Which pollutants responded most strongly?

## Dataset

- **Source:** [Air Quality Data in India (2015-2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india), based on CPCB data
- **File:** `city_day.csv`, 26 cities, daily records from 2015-01-01 to 2020-07-01
- **Key columns:** City, Date, PM2.5, PM10, NO2, SO2, CO, O3, AQI, AQI_Bucket

## Key Findings

1. **Lockdown cut AQI by about 38%:** mean AQI fell from 140.7 (pre-lockdown) to 87.8 (lockdown).
2. **Post-lockdown AQI fell further, to 75.6**, so the lockdown was not the only driver. Seasonal effects such as monsoon rains also contributed.
3. **[Most improved city]** saw the largest reduction at **[X]%**, while **[least improved city]** changed the least.
4. **[Pollutant]** dropped the most during lockdown (**[X]%**), while **O3 [rose/changed by X%]**.

> Replace the bracketed values with the exact numbers from your final notebook output.

## Preview

![AQI by lockdown period](images/aqi_by_period.png)

## Methodology

1. Data cleaning: missing values, date parsing, IQR-based outlier removal for AQI
2. Exploratory analysis: city rankings, yearly trend, AQI categories, pollutant correlations
3. COVID-19 impact analysis: pre-lockdown vs lockdown vs post-lockdown comparison
4. City-wise and pollutant-wise change analysis

## Tools Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter, uv

## Limitations

- The three 2020 periods fall in different seasons, so the lockdown effect cannot be fully isolated from seasonality.
- The 2020 data ends in July, and cities have uneven amounts of missing data.

## Run Locally

```bash
git clone https://github.com/ompatil05/covid-air-quality-india.git
cd covid-air-quality-india
uv sync
uv run jupyter lab
```

Open `analysis.ipynb` and run all cells.

## Project Structure

```
├── analysis.ipynb      # Full analysis notebook
├── index.html          # Exported report (GitHub Pages)
├── city_day.csv        # Dataset
├── pyproject.toml      # Dependencies (uv)
└── uv.lock
```

## Author

**Om Patil**: [GitHub](https://github.com/ompatil05)
