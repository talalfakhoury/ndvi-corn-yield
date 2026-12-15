# Predicting County Corn Yields from Satellite Data

DS 4420 final project by Omar Jibrell, Talal Fakhoury and Bradley Chung.

We used satellite images (NDVI) to predict corn yields for counties in Iowa, Illinois and Nebraska from 2000 to 2025, and compared three models.

## Files

- `project_bayes_model.ipynb`: Bayesian linear regression
- `lstm_model.ipynb`: LSTM
- `mlp_model.ipynb`: MLP, plus the data pipeline and corn price analysis
- `data/model_table.csv`: one row per county per year, with yield and monthly NDVI
- `data/model_table_16day.csv`: same rows, with NDVI every 16 days plus weather

## How to run

1. Open a notebook in Google Colab.
2. Upload the files from `data/` (or put them in Google Drive under `crop_yield`).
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
