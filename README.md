# German Electricity Demand Forecasting

Time series case study for Advanced Research Topics, Assignment 1. Weekly German electricity demand (OPSD, 2015 to September 2020) is modelled with benchmark forecasts, SARIMA, SARIMAX with temperature and holiday regressors, gradient boosting on engineered features, and an LSTM on the hourly series. All models are evaluated on the same 104-week (2 year) test window.

## Contents

```
24099418_time_series_analysis_code.ipynb    all analysis (assignment parts 1-7)
24099418_time_series_analysis_report.docx   6-8 page report (part 8)
requirements.txt          python dependencies
figures/                  all plots exported from the notebook
cache/                    created on first run; grid search results and LSTM weights
prepared/                 created on first run; resampled series as csv
```

## How to run

1. Install dependencies (Python 3.10+):

   ```
   pip install -r requirements.txt
   ```

2. Open `24099418_time_series_analysis_code.ipynb` and run all cells.

The notebook downloads the OPSD load data (~130 MB) on first run if `time_series_60min_singleindex.csv` is not present, and fetches Berlin temperature from the Open-Meteo archive API (falls back to a local `berlin_temperature.json` if the API is unreachable).

## Runtime

The first full run takes roughly 30-45 minutes, most of it in the SARIMA grid search and LSTM training. These steps cache their results in `cache/`, so later runs finish in a few minutes. Delete `cache/` to force a full recompute. Random seeds are fixed for numpy and torch.

## Data sources

- Load: Open Power System Data, time series package, snapshot 2020-10-06, column `DE_load_actual_entsoe_transparency`
- Temperature: Open-Meteo historical archive API, Berlin (52.52 N, 13.41 E), daily mean
- Holidays: `holidays` python package, Germany

## Notes

- The weekly series is the mean hourly load per week in GW.
- Forecasts labelled "conditional" use observed test-period temperature and would need a weather forecast or climatology in operational use.
- The seasonal naive benchmark is reported both fixed-origin (training data only) and recursive (test actuals fed back in); the fixed-origin version is the fair comparison for 2-year-ahead forecasts.
