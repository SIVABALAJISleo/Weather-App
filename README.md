# Weather App — OpenWeatherMap API

A responsive, zero-dependency weather application built with **Vanilla JavaScript** and integrated with the **OpenWeatherMap API**. It presents real-time conditions alongside extended meteorological and environmental metrics—including Air Quality Index (AQI), Real Feel (apparent temperature), humidity, daily high/low temperatures, wind speed and direction, visibility, atmospheric pressure, and sunrise/sunset times.

**Live Demo:** WeatherAppUsingOpenWeatherMapAPI

## Key Metrics & Features

* **Temperature & Comfort:** Current temperature, Real Feel, and daily high/low bounds.
* **Atmosphere & Air Quality:** Air Quality Index (AQI), humidity, visibility, and barometric pressure.
* **Wind Telemetry:** Wind speed and directional indicators.
* **Solar Timing:** Localized sunrise and sunset timestamps.

## Configuration

An OpenWeatherMap API key is required to fetch live data:

1. Create a free account or sign in at [OpenWeatherMap](https://openweathermap.org/).
2. Open your account profile and navigate to **API Keys**.
3. Generate and copy a new API key.
4. Open `script.js` in the project directory and replace the `YOUR_API_KEY` placeholder:

```javascript
const API_KEY = 'YOUR_API_KEY';

```

> **Security Note:** Client-side API keys are visible in browser network traffic. For production deployments, proxy requests through a backend or serverless function and restrict key usage where supported.

## Screenshots

*Add desktop and mobile captures of the dashboard views (current conditions, AQI/metrics breakdown, and search states) here.*
