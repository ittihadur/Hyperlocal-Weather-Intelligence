# Hyperlocal Weather Intelligence

A weather forecasting project for Dhaka, Bangladesh. The first goal is to predict the chance of rain in the next 6 hours from five years of hourly weather data.

**Status:** data cleaning, exploratory analysis, simple baselines and the first rain model are done. The chosen model, XGBoost, has passed its final test on 2025.

## Data

Hourly data from 1 January 2021 to 31 December 2025 (43,824 hours, none missing), from the [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api). All times are Dhaka local time (UTC+6).

| File | Source | Variables used | Grid point |
|---|---|---|---|
| `dhaka_era5_land_2021_2025.csv` | ERA5-Land, about 11 km grid | Temperature, dew point, relative humidity | 23.70, 90.40 |
| `dhaka_era5_2021_2025.csv` | ERA5, about 25 km grid | Precipitation, cloud cover, wind, pressure | 23.75, 90.50 |
| `processed/dhaka_weather_cleaned.parquet` | Both files joined by time | All of the above | |

**Why two sources?** In the ERA5 file, temperature and humidity jump at the same hours every day. ERA5-Land changes smoothly, so those variables come from there. `data_cleaning.ipynb` shows the comparison.

## Notebooks

1. `data_cleaning.ipynb` checks the raw files, joins them and saves the cleaned Parquet file.
2. `EDA.ipynb` explores distributions, correlations, daily and seasonal patterns, autocorrelation and rain frequency.
3. `rain_baselines.ipynb` builds the rain target and scores two simple baselines.
4. `rain_models.ipynb` trains logistic regression and XGBoost and compares them with the baselines.
5. `final_test.ipynb` retrains the chosen model on 2021–2024 and tests it once on 2025.

## Main findings

- **Rain is strongly seasonal.** The chance of at least 1 mm in the next 6 hours is 1–2% from November to February and 41–51% from June to September.
- **Time of day matters.** In the monsoon, rain is most common around 11:00 and least common around 20:00.
- **Rain has a short memory.** Recent rain helps predict the next few hours, but the effect fades quickly.
- **Most rain is light.** 62% of rainy hours have less than 0.5 mm, but they bring only 14% of the total rain.

## Results

Target: at least 1 mm of rain in total over the next 6 hours.

- **2024** was used to choose the model. Everything was trained on 2021–2023.
- **2025** is the final test, scored once. Everything was retrained on 2021–2024 with the same settings.

| Method | Brier 2024 | Brier 2025 | PR-AUC 2024 | PR-AUC 2025 |
|---|---|---|---|---|
| Constant (no skill) | 0.173 | 0.184 | 0.222 | 0.242 |
| Persistence | 0.134 | 0.137 | 0.443 | 0.483 |
| Seasonal average | 0.134 | 0.138 | 0.508 | 0.546 |
| Logistic regression | 0.098 | 0.096 | 0.757 | 0.785 |
| **XGBoost** | **0.094** | **0.092** | **0.773** | **0.803** |

Lower is better for the Brier score, and higher is better for PR-AUC.

On 2025, XGBoost removes about half of the no-skill error (50%, 95% range 44–57%). The monsoon is the hardest season: from June to September its Brier score is 0.170, against 0.251 for the seasonal average.

## Running it

You need Python 3.10 or later.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost pyarrow jupyter
jupyter notebook
```

Run `data_cleaning.ipynb` first. The other notebooks use the file it saves.

## Next steps

- [x] Build the rain target (at least 1 mm in total over the next 6 hours)
- [x] Build simple baselines: persistence and seasonal averages
- [x] Train logistic regression and XGBoost, scored on a later year than they were trained on
- [x] Run the final test of the chosen model on 2025
- [ ] Compare the data with a Dhaka weather station
- [ ] Add more locations in Dhaka

## Limitations

- ERA5 and ERA5-Land are reanalysis data: estimates that combine observations with a weather model, not direct station measurements.
- The project covers one location so far. The grids are too coarse to separate most Dhaka neighbourhoods, so truly hyperlocal forecasts will need station data.
- Live forecasts will probably score worse than these results. ERA5 values for an hour can use observations made after that hour, and ERA5 is published several days late.

## Data credits

Weather data by [Open-Meteo.com](https://open-meteo.com/), based on ERA5 and ERA5-Land from the Copernicus Climate Change Service (ECMWF).
