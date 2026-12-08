# IRDR0020 drought and wildfire workshop data

Pre-downloaded data for the IRDR0020 drought and wildfire workshop, so that the notebook does not depend on the data services during the session.

| File | Contents |
|---|---|
| `places.csv` | The nine workshop places, the name and country the Open-Meteo place search found, and their latitude and longitude. |
| `<place>.csv` | One row per day, 1 January 1981 to 30 November 2026, ERA5, for the grid square containing the place: `rain` (daily precipitation, mm), `temp` (mean 2 m temperature, °C), `tmax` (maximum 2 m temperature, °C), `rh_min` (lowest 2 m relative humidity, %), `wind` (strongest 10 m wind speed, m/s), `demand` (FAO-56 reference evapotranspiration, mm). Days run in local time. |
| `noaa_spi_california_south_coast.csv` | NOAA's official Standardized Precipitation Index at 1, 3, 6, 12 and 24 months (`spi1` … `spi24`), monthly from 1895, for California climate division 6 (South Coast, including Los Angeles). |

Read directly in Python, for example:

```python
import pandas as pd
url = "https://raw.githubusercontent.com/ClimateJain/climate-data/main/IRDR0020_drought/"
daily = pd.read_csv(url + "los-angeles.csv", index_col="date", parse_dates=True)
noaa = pd.read_csv(url + "noaa_spi_california_south_coast.csv", index_col="month", parse_dates=True)
```

ERA5: Hersbach et al. (2020), Copernicus Climate Change Service, downloaded from the Open-Meteo historical weather API (CC BY 4.0) in December 2026; contains modified Copernicus Climate Change Service information 2026. SPI: NOAA National Centers for Environmental Information, nClimDiv climate division data (Vose et al. 2014), https://www.ncei.noaa.gov/pub/data/cirs/climdiv/, release of 5 November 2026.
