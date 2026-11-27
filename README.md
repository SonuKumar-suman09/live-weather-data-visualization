# Live Weather Data Dashboard

A Streamlit dashboard that retrieves current weather observations from the OpenWeatherMap Current Weather API for a curated set of cities, prepares the returned data, and presents comparative visualizations.

## Features

- Fetches current conditions for 50 selected cities.
- Displays temperature, feels-like temperature, humidity, pressure, wind speed, visibility, weather condition, sunrise, sunset, and cloudiness.
- Derives daylight duration and converts visibility and wind speed into display-friendly units.
- Presents temperature and wind comparisons, weather-condition distribution, humidity distribution, visibility-versus-temperature, and feels-like-versus-humidity charts.

## Architecture

```text
OpenWeatherMap API
        |
        v
Python requests client
        |
        v
Collect city weather JSON
        |
        v
Pandas DataFrame
        |
        v
Data cleaning and unit conversion
        |
        v
Streamlit table + Matplotlib / Seaborn charts
```

## Technology stack

- Python
- Streamlit
- Requests
- Pandas
- Matplotlib
- Seaborn
- OpenWeatherMap Current Weather API

## Setup

**Prerequisites:** Python 3.9+ and an OpenWeatherMap API key.

```bash
git clone https://github.com/SonuKumar-suman09/live-weather-data-visualization.git
cd live-weather-data-visualization

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
```

Set the API key as an environment variable before running:

**Windows PowerShell**
```powershell
$env:OPENWEATHER_API_KEY="your_api_key"
streamlit run weather.py
```

**macOS / Linux**
```bash
export OPENWEATHER_API_KEY="your_api_key"
streamlit run weather.py
```

For Streamlit Community Cloud, add `OPENWEATHER_API_KEY` under the app's **Settings → Secrets**:

```toml
OPENWEATHER_API_KEY = "your_api_key"
```

Never commit API keys, `.env` files, or Streamlit secrets to Git.

## Screenshots and demo

No screenshot assets or verified public deployment URL are currently included in this repository. Add genuine dashboard screenshots under `screenshots/` and link a live deployment here after publishing it.

## Current limitations

- The dashboard requests current conditions, not historical observations or forecasts.
- The city list is fixed in the application code.
- API availability, rate limits, and returned city data depend on the OpenWeatherMap account and service.
- The charts summarize the cities successfully returned by the API at the time of the request.

## Author

**Sonu Kumar Suman** · [GitHub](https://github.com/SonuKumar-suman09) · [Portfolio](https://sonu123.vercel.app/)
