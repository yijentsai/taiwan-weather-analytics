# Taiwan Historical Weather Analytics

**Live demo:** https://taiwan-weather-analytics-qkyw7jp4gz2q9zmezsx8ob.streamlit.app/

A bilingual (English / 繁體中文) Streamlit dashboard that turns three years of daily temperature and rainfall data for 22 Taiwanese cities and counties into seasonal-timing signals for apparel retail: when to launch seasonal products, how to plan stock, and when to run campaigns.

![App screenshot](docs/screenshot.png)

## Why I built this

In apparel retail, the timing of seasonal changeovers (換季) is usually decided by gut feel. I wanted a data-based answer to questions like *"When does it actually start getting warm in Taichung?"* and *"Is this autumn running later than past years?"*

## Features

- **Live KPIs:** 30-day mean temperature, rainfall and rainy days, each compared with the same period last year.
- **Climate trend:** weekly min–max and mean temperature with weekly cumulative rainfall, filterable to the last 6 months, last year or all years.
- **Year-over-year comparison:** the same month compared across years to show whether it ran warmer, cooler or wetter.
- **Season-signal timeline:** the first day the 7-day mean temperature crosses a threshold marks a season signal. Each year's signal dates are compared with the historical average, and this year's date is estimated when it has not happened yet.
- **Merchandise planning heatmap:** the share of days in each month that fall into each clothing temperature band, as a guide for the monthly product mix.
- **22 locations** across northern, central, southern and eastern Taiwan and the outlying islands.

## Tech stack

| Layer | Tools |
|---|---|
| Data source | [Open-Meteo](https://open-meteo.com/) Historical Weather API and Forecast API (no API key needed) |
| Processing | Python, pandas, NumPy |
| Visualization | Plotly, Streamlit |
| Caching | `st.cache_data` (6-hour cache for history, 1-hour for recent data) to limit API calls |
| Deployment | Streamlit Community Cloud |
| Automation | GitHub Actions scheduled workflow (every 3 hours) that opens the app in a headless Playwright browser so it does not go to sleep |

## How it works

1. Daily weather data for the selected city is pulled from the Open-Meteo archive API. Because the archive lags by a few days, the most recent days are filled in from the forecast API.
2. pandas aggregates the data into weekly and monthly views. A month only counts once it has at least 20 days of data, so partial months do not skew the comparison.
3. A 7-day rolling mean finds the first day each year crosses each season threshold.
4. Results are rendered as interactive Plotly charts and HTML tables in Streamlit.

## Run locally

```bash
git clone https://github.com/yijentsai/taiwan-weather-analytics.git
cd taiwan-weather-analytics
pip install -r requirements.txt
streamlit run main.py
```

## Project structure

```
├── main.py                          # Streamlit app: data fetching, processing, charts
├── requirements.txt
├── .github/workflows/keep-awake.yml # Scheduled job that keeps the live demo awake
└── .devcontainer/                   # Dev container configuration
```

## Author

**Yi-Jen Tsai**, Data Engineer
[LinkedIn](https://www.linkedin.com/in/yi-jen-tsai-938903372/) · [Portfolio](https://yijentsai.github.io/portfolio/)
