# Predicting County Corn Yields from Satellite Data

DS 4420 final project by Omar Jibrell, Talal Fakhoury and Bradley Chung.

We used satellite images (NDVI) to predict corn yields for counties in Iowa, Illinois and Nebraska from 2000 to 2025, and compared three models.

## Files

- `project_bayes_model.ipynb`: Bayesian linear regression
- `lstm_model.ipynb`: LSTM
- `mlp_model.ipynb`: MLP, plus the data pipeline and corn price analysis

## How to run

1. Open a notebook in Google Colab.
2. Put `model_table.csv` and `model_table_16day.csv` in Google Drive under `crop_yield`. The appendix of `mlp_model.ipynb` builds them from Earth Engine.
3. Run all cells.

## Results

Test error (RMSE, bushels per acre), predicting each year from 2010 to 2025 using only earlier years:

| Data through | Bayesian | LSTM | MLP |
|---|---|---|---|
| June | 26.9 | 29.1 | 27.8 |
| July | 21.7 | 21.0 | 21.2 |
| August | 20.7 | 19.5 | 19.8 |
| September | 20.7 | 19.6 | 20.5 |

All three models become reliable once July's satellite data comes in.

## Data sources

USDA NASS Quick Stats (yields), MODIS NDVI through Google Earth Engine, GRIDMET (weather), Yahoo Finance (corn futures, ZC=F).
