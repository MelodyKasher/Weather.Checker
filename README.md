# Weather Checker

A small web app that shows the current weather and a 24-hour temperature forecast for any city.

**Live app:** https://weatherchecker-n3fbtbypv92ryrgufaporc.streamlit.app/

The app may be asleep if it has not been used recently. Click "Yes, get this app back up!" and wait for it to load.

## What it does

1. The user enters a city name.
2. The app requests live data from the OpenWeatherMap REST API.
3. It shows the current temperature and humidity in an interactive Plotly chart.
4. It shows the forecast for about the next 24 hours, in 3-hour steps, in a Matplotlib line chart.

If the city is not found or the API returns an error, the app shows a message.

## Why I built it

This was a Python course project to practise calling a REST API, reading JSON, building a simple interface, plotting data and deploying an app.

## Tools

Python, Streamlit, Requests, Plotly, Matplotlib, Poetry

## Run it locally

You need Python 3.10 or higher, Poetry, and a free OpenWeatherMap API key.

1. Install the dependencies:

   ```bash
   poetry install
   ```

2. Create a file named `.streamlit/secrets.toml` in the project folder containing:

   ```toml
   api_key = "YOUR_OPENWEATHERMAP_API_KEY"
   ```

   This file is listed in `.gitignore` and must not be uploaded.

3. Start the app:

   ```bash
   poetry run streamlit run main.py
   ```

4. Open http://localhost:8501 in a browser.

The file to run is `main.py`.
