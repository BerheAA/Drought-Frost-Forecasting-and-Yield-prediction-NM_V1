# New Mexico Drought, Frost & Yield Early Warning Dashboard

Streamlit-based early warning system for **New Mexico**, providing:

- Meteorological drought indicators (SPI-30, SPI-90)
- Root-zone soil moisture (% of field capacity)
- Frost risk (10-day Tmin forecast)
- Growing Degree Days (GDD), heat and freeze statistics
- Simple and ML-based yield forecasting
- County-level overview for Extension

## How to run

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Data folder

The `data/` folder contains placeholder CSV files and templates you can replace with real New Mexico data:

- climate_fallback.csv
- soil_moisture_fallback.csv
- forecast_fallback.csv
- ssurgo_newmexico.csv
- openet_et_nm.csv
- freeze_climatology_nm.csv (optional, not strictly required)
- yield_training_data.csv
- yield_model.pkl (created after you train a model)
