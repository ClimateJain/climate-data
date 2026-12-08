# IRDR0020 drought and wildfire workshop data

Pre-downloaded data for the IRDR0020 drought and wildfire workshop, so that the notebook does not depend on the data services during the session.

| File | Contents |
|---|---|
| `places.csv` | The nine workshop places, the name and country the Open-Meteo place search found, their latitude and longitude, and the file with their data. |
| `<place>.csv` | One row per day, 1 January 1981 to 30 November 2026, ERA5, for the grid square containing the place: `rain` (daily precipitation, mm), `temp` (mean 2 m temperature, °C), `tmax` (maximum 2 m temperature, °C), `rh_min` (lowest 2 m relative humidity, %), `wind` (strongest 10 m wind speed, m/s), `soil_top` (volumetric soil moisture 0–7 cm, m³/m³), `soil_deep` (volumetric soil moisture 28–100 cm, m³/m³). Days run in local time. |
| `noaa_drought_california_south_coast.csv` | NOAA's official Standardized Precipitation Index at 1, 3, 6, 12 and 24 months (`spi1` … `spi24`) and Palmer Drought Severity Index (`pdsi`), monthly from 1895, for California climate division 6 (South Coast, including Los Angeles). |
| `noaa_vegetation_health.csv` | NOAA STAR weekly vegetation health, 1982 to November 2026, averaged over the cropland of the region containing each place (`region`): `ndvi` (smoothed NDVI), `vci` (Vegetation Condition Index), `tci` (Temperature Condition Index), `vhi` (Vegetation Health Index, 0–100; below 40 = stressed). `date` is the middle of the week. No data for Hawaii (Lahaina). |
| `metoffice_rainfall_<region>.txt`, `metoffice_tmean_<region>.txt` | Met Office HadUK-Grid areal series for the UK, England, Scotland, Wales and Northern Ireland: monthly, seasonal and annual total rainfall (mm, from 1836) and mean temperature (°C, from 1884), as published (the last row is the current, incomplete year). |

Read directly in Python, for example:

```python
import pandas as pd
url = "https://raw.githubusercontent.com/ClimateJain/climate-data/main/IRDR0020_drought/"
daily = pd.read_csv(url + "los-angeles.csv", index_col="date", parse_dates=True)
noaa = pd.read_csv(url + "noaa_drought_california_south_coast.csv", index_col="month", parse_dates=True)
rain = pd.read_csv(url + "metoffice_rainfall_england.txt", skiprows=5, sep=r"\s+", na_values="---").iloc[:-1]
```

**Sources.** ERA5: Hersbach et al. (2020), Copernicus Climate Change Service, downloaded from the Open-Meteo historical weather API (CC BY 4.0) in December 2026; contains modified Copernicus Climate Change Service information 2026. SPI and PDSI: NOAA National Centers for Environmental Information, nClimDiv climate division data (Vose et al. 2014), https://www.ncei.noaa.gov/pub/data/cirs/climdiv/ and Climate at a Glance, release of 5 November 2026. Vegetation health: NOAA STAR Global Vegetation Health Products (Kogan 1995), https://www.star.nesdis.noaa.gov/smcd/emb/vci/. Met Office HadUK-Grid areal series, https://www.metoffice.gov.uk/research/climate/maps-and-data/uk-and-regional-series, downloaded 8 December 2026; contains public sector information licensed under the Open Government Licence v3.0.
