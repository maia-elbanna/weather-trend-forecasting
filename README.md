# Global Weather Trend Forecasting

Forecasting next-day temperature and exploring weather patterns with the Kaggle [World Weather Repository](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository).

## PM Accelerator Mission
By making industry-leading tools and education available to individuals from all backgrounds, we level the playing field for future PM leaders. This is the PM Accelerator motto, as we grant aspiring and experienced PMs what they need most – Access. We introduce you to industry leaders, surround you with the right PM ecosystem, and discover the new world of AI product management skills.

## Data
170,928 rows and 41 columns, from 16 May 2024 to 13 October 2026. The dataset is updated daily, so a newer download will give different numbers.

## How to run
**On Kaggle:** import the notebook, add the World Weather Repository as input, and click Run All.

**Locally:**
1. `pip install -r requirements.txt`
2. Put `GlobalWeatherRepository.csv` in the same folder as the notebook.
3. Open the notebook with `jupyter notebook` and run all cells.

## Method
1. **Cleaning:** removed duplicate-unit columns and one-off locations, replaced impossible values with the location's previous reading, kept statistical outliers, and standardised key numeric columns.
2. **EDA:** temperature and precipitation trends, distributions and correlations.
3. **Anomaly detection:** z-score by location and month, and Isolation Forest.
4. **Forecasting:** Ridge regression, random forest, gradient boosting and an average of the three, compared with two simple baselines. The last 60 days were held out for testing.
5. **Further analysis:** feature importance (three methods), air quality, maps, and continent and country comparisons.

## Forecasting results

| Model | MAE (°C) | RMSE (°C) | R² |
|---|---|---|---|
| Ensemble (average of 3) | 1.241 | 1.821 | 0.931 |
| Gradient boosting | 1.246 | 1.825 | 0.931 |
| Random forest | 1.246 | 1.838 | 0.930 |
| Ridge regression | 1.298 | 1.864 | 0.928 |
| Baseline: previous reading | 1.345 | 2.037 | 0.914 |
| Baseline: 7-reading average | 1.509 | 2.189 | 0.901 |

The ensemble cut MAE by about 8% against repeating the previous reading. Its lead over the other two tree models is negligible.

## Main findings
- On 17 August 2026, 104 of 194 readings were temperature anomalies, against none on the three days either side. I replaced that day's measurements with each location's previous reading.
- The previous reading is by far the most important forecasting feature.
- Ozone tends to be higher in drier and warmer conditions. These are correlations and do not show cause.
- Asia and Oceania were the warmest continents at 24.9°C and Europe the coolest at 13.8°C.
- Median PM2.5 by country was highest in Saudi Arabia, China and India.

## Limitations
- The typical reading time became several hours earlier between 2024 and 2026, so I do not claim any warming or cooling trend. This also affects monthly and country comparisons.
- The models were tested on only one 60-day period.
- The forecast is for the next recorded reading, not a daily average or maximum.
