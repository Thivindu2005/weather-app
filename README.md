# 🌦️ Weather App

A real-time weather dashboard for Sri Lanka with a **liquid glass (glassmorphism)** design. Search a Sri Lankan city or click anywhere on the interactive map to see live weather for that place.

🔗 **Live demo:** [thivindu2005.github.io/weather-app](https://thivindu2005.github.io/weather-app/)

## 📸 Screenshots

### Dashboard (Week view)
![Weather dashboard week view](screenshots/dashboard.png)

### Interactive map and Today view
![Interactive map and hourly forecast](screenshots/map-today.png)

## ✨ Features

- Live weather for any location in Sri Lanka, with no API key needed
- Interactive Leaflet map: click a city marker or anywhere on the map to load its weather
- City search with Sri Lankan results listed first
- **Today** view: 24-hour forecast and rainfall chart (mm)
- **Week** view: 7-day forecast with high, low and rain chance
- UV index, wind speed and direction, humidity, visibility, sunrise and sunset
- Air quality: US AQI, PM2.5, PM10 and ozone
- °C / °F toggle
- Loading state, friendly error message and a Retry button
- Responsive layout for desktop, tablet and mobile

## 🛠️ Built With

| Technology | Used for |
|---|---|
| HTML5 | Page structure |
| CSS3 | Liquid glass design and responsive layout |
| JavaScript (ES6+) | API requests and updating the dashboard |
| [Open-Meteo APIs](https://open-meteo.com/) | Forecast, Air Quality and Geocoding data (free, no key) |
| [Leaflet.js](https://leafletjs.com/) | Interactive map |
| CARTO tiles (OpenStreetMap data) | Map background |

## 🚀 Getting Started

You need a web browser and an internet connection (for weather data and map tiles).

### Option 1: Clone with Git

```bash
git clone https://github.com/Thivindu2005/weather-app.git
cd weather-app
```

### Option 2: Download the ZIP

1. Click the green **Code** button on this repository page.
2. Choose **Download ZIP**.
3. Unzip the file and open the folder.

### Run the project

**Using VS Code (recommended)**

1. Open the project folder in [VS Code](https://code.visualstudio.com/).
2. Install the **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server**.
4. The app opens in your browser, loading Colombo by default.

**Without VS Code**

Double-click `index.html` to open it in your browser.

## 📁 Project Structure

```
weather-app/
├── index.html      # Page structure
├── styles.css      # Liquid glass styling and layout
├── app.js          # API calls, map, search and rendering
├── screenshots/    # Images used in this README
└── README.md
```

## ⚙️ How It Works

1. `loadPlace()` requests the forecast from the Open-Meteo Forecast API for the chosen latitude and longitude.
2. Air quality loads separately from the Air Quality API, so a failure there does not break the weather.
3. Render functions fill each card from the JSON response.
4. Clicking the map, a city marker or a search result calls `loadPlace()` again with the new location.

## 🧰 Troubleshooting

| Problem | Fix |
|---|---|
| Map is grey or blank | Check your internet connection, then hard refresh with `Ctrl + Shift + R` |
| Data shows `--` | Click **Retry**, or check that you are online |
| Search shows no results | Try a different spelling, for example `Kandy` |

## 🙏 Credits

- Weather data by [Open-Meteo](https://open-meteo.com/)
- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, tiles © [CARTO](https://carto.com/)
- Map library: [Leaflet](https://leafletjs.com/)

## 👤 Author

**Thivindu** · [GitHub](https://github.com/Thivindu2005)
