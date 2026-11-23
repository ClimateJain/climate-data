# IRDR0020 windstorm workshop data

Teaching data for the IRDR0020 windstorm (extratropical cyclone) catastrophe-modelling workshop. The storms and the insurance portfolio are imagined examples for teaching.

| File | Contents |
|---|---|
| `CRE_Grid_Weights.csv` | Links a 0.25° grid over Great Britain to 93 CRESTA zones (postcode areas; London as one zone). `Weight` is the fraction of overlap; weights sum to 1 per zone. |
| `Hist_Grid_Gusts.csv` | Peak gust (m/s) per grid point for four example historic storms: Albatross, Bluejay, Cormorant, Dove. |
| `Hist_loss.xlsx` | Total insured value (TIV) and loss per CRESTA zone for the same four storms. |
| `StochGustByCRE.csv` | Gust (m/s) per CRESTA zone for 1,000 years of stochastic storms, with the year of each storm. |

Read directly in Python, for example:

```python
import pandas as pd
url = "https://raw.githubusercontent.com/ClimateJain/climate-data/main/IRDR0020_windstorms/"
stoch = pd.read_csv(url + "StochGustByCRE.csv")
hist = pd.read_excel(url + "Hist_loss.xlsx")
```

## Pre-downloaded ERA5 and climate-model data (used in the notebook's real-storm and city sections)

| File | Contents |
|---|---|
| `cities.csv` | The 12 workshop cities and their latitude and longitude. |
| `city_gusts.csv` | Daily maximum 10 m wind gust (m/s), 1981–2025, ERA5, for each city (one column per city). |
| `city_projections.csv` | For each city, climate model (CMIP6 HighResMIP) and year 1950–2050: the strongest daily maximum 10 m wind (m/s) and the number of days above the model's own 1981–2010 99th percentile. |
| `real_storm_gusts.csv` | Daily maximum gust (m/s, ERA5) at the approximate centre of each CRESTA zone, the maximum over the day before to the day after each storm's date (one column per storm date). |
| `storm_pressure_YYYY-MM-DD.csv` | Hourly mean sea-level pressure (hPa, ERA5) on a 2° grid (42–66°N, 30°W–12°E), from two days before to the day after the storm's date (UTC); one column per grid point, named `lat_lon`. |

ERA5: Hersbach et al. (2020), Copernicus Climate Change Service; climate projections: CMIP6 HighResMIP (Haarsma et al. 2016). Both downloaded from the Open-Meteo APIs (CC BY 4.0) in November 2026.
