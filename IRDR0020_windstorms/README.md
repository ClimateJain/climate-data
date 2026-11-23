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
