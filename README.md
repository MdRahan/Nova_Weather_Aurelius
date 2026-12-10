# Nova Weather — Aurelius v5.0

**Nova Weather** is a zero-dependency, browser-based weather guide featuring **Aurelius**—a conversational weather assistant built to turn raw meteorological forecasts into clear, everyday briefings and practical planning advice.

**Live App:** `https://mdrahan.github.io/Nova_Weather_Aurelius/`

---

## Overview

Most weather apps show raw numbers and complex charts without telling you what the forecast actually means for your day. I built **Nova Weather (Aurelius v5.0)** so family members, friends, classmates, and local users can check daily weather on any device—no sign-ups, API keys, payments, or GPS permissions required.

### Key Features
* **Conversational Weather Briefings:** Aurelius summarizes current conditions, today's outlook, tomorrow's shift, outfit suggestions, activity advice, and forecast confidence in plain language.
* **Dynamic Atmospheric UI:** The background sky theme automatically adapts to live conditions (sunny, cloudy, rainy, snowy, or stormy).
* **Global City Search & Autocomplete:** Powered by OpenStreetMap Nominatim with disambiguation for matching city names worldwide.
* **Today, Tomorrow & 7-Day Outlook:** High/low temperatures, precipitation totals and probabilities, wind speed/direction, UV index, and sunrise/sunset times.
* **Daily Planning Scores:** Instant 0–100 scores for **Outdoor**, **Umbrella**, **Travel**, and **Comfort** planning, alongside air quality metrics (`US AQI`, `PM2.5`, `PM10`) where available.
* **Favorites & Recent Searches:** Saves starred locations and recent queries locally in the browser using `localStorage`.

---

## How to Use

1. Open the live web app: `https://mdrahan.github.io/Nova_Weather_Aurelius/`
2. Type any city name (e.g., *Dhaka*, *London*, *Zurich*, *Cambridge*) into the search box and select the matching location from the dropdown—or click **Get Weather**.
3. Read **Aurelius' briefing** at the top, inspect **Today**, **Tomorrow**, and the **7-day outlook**, and check the **Planning Scores** at the bottom.
4. Click **Add to favorites** to pin frequently checked cities for one-tap access.

---

## Architecture & Data Sources

The entire application is engineered as a single, self-contained HTML/CSS/JavaScript file (`index.html`) with zero external build tools or backend servers:
* **Geocoding & City Search:** [OpenStreetMap Nominatim API](https://nominatim.openstreetmap.org/)
* **Weather Forecast Data:** [Open-Meteo Weather Forecast API](https://open-meteo.com/)
* **Air Quality Data:** [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api)
* **Client-Side Persistence:** Browser `localStorage` for Favorites and Recent Searches

---

## Running Locally

Because Nova Weather is a static client-side web app, you can run it anywhere:
1. Clone or download this repository.
2. Open `index.html` in any modern desktop or mobile browser (or serve the folder with any static server such as `python -m http.server`).

---

## Developer

Developed by **Md Rakibul Islam Rahan** (2026)


## License

This project is licensed under the MIT License - see the LICENSE file for details.

