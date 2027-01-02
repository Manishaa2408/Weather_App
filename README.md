# 🌦️ Weather App

A simple, responsive weather app built with **HTML, CSS, and JavaScript**. Search for a city to see its current temperature, weather condition, humidity, and wind speed, fetched live from the [OpenWeatherMap API](https://openweathermap.org/api).

The interface uses a glassmorphism-style card over a full-screen background image, with weather icons that change to match the current conditions.

## ✨ Features

- 🔍 **City search** — enter a location name and click the search button to fetch its current weather
- 🌡️ **Current temperature** — converted from Kelvin and displayed in degrees Celsius (°C)
- 📝 **Weather description** — a short summary of the current conditions, such as "clear sky" or "light rain"
- 💧 **Humidity** — shown as a percentage
- 🌬️ **Wind speed** — displayed alongside the humidity in the details section
- 🖼️ **Dynamic weather icons** — the illustration changes for clear, cloudy, rainy, snowy, hazy, and misty conditions
- 🚫 **Location-not-found state** — a friendly message and illustration appear when a city can't be found
- 📱 **Responsive layout** — media queries adapt the card, text, and icons for tablets and mobile screens

## 🛠️ Tech Stack

| Technology | Used for |
| --- | --- |
| HTML5 | Page structure and search interface |
| CSS3 | Glassmorphism styling, background image, and responsive breakpoints |
| JavaScript (ES6) | Fetching and rendering live weather data with `fetch` and `async`/`await` |
| [OpenWeatherMap API](https://openweathermap.org/api) | Current weather data by city name |
| [Font Awesome](https://fontawesome.com/) | Search, humidity, and wind icons |
| [Google Fonts](https://fonts.google.com/) | Poppins and Ruda typefaces |

No frameworks or build tools are required — the app runs as plain static files in the browser.

## 🚀 Getting Started

### Prerequisites

- A modern web browser
- An internet connection (for the weather API, fonts, and icons)
- A free [OpenWeatherMap API key](https://openweathermap.org/appid)

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Manishaa2408/Weather_App.git
   cd Weather_App
   ```

2. No key is stored in the code. The first time you search, the app asks for your own free OpenWeatherMap API key and stores it only in your browser's `localStorage`.

   > ⚠️ **Note:** Never commit an API key to this repository. Each visitor uses their own key; if a key is rejected, the app clears it and asks again on the next search.

3. Open `index.html` in your browser, or serve the folder with a local server:

   ```bash
   npx serve .
   ```

4. Type a city name into the search box and click the search button.

## 🔄 How It Works

1. The user enters a city name and clicks the search button.
2. `script.js` sends a request to the OpenWeatherMap current weather endpoint:

   ```text
   https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}
   ```

3. If the API returns a `404`, the app shows the "Location not Found" state.
4. Otherwise, it updates the temperature, description, humidity, and wind speed on the card, and swaps the weather illustration based on the main condition returned by the API.

## 📁 Project Structure

```text
Weather_App/
├── index.html              # Page structure and weather card
├── style.css               # Styling and responsive layout
├── script.js               # API request and DOM updates
├── app-icon.jpg            # Favicon
├── backg.jpg               # Background image
├── clear.png               # Weather condition icons
├── clouds.png
├── cloud_def.png
├── drizzle.png
├── mist.png
├── rain.png
├── snow.png
└── location-not-found.svg  # Illustration for unknown locations
```

## 🌱 Future Improvements

- [ ] Search with the **Enter** key, not just the button
- [ ] Loading indicator and better error handling for network failures
- [ ] "Use my location" support with the Geolocation API
- [ ] Hourly and 5-day forecasts
- [ ] °C / °F unit toggle
- [x] Keep API keys out of the code (bring your own key, stored in the browser)
- [ ] Optional: move requests behind a backend proxy for a no-key public demo
- [ ] Icons for more conditions, such as thunderstorms and drizzle

## 👩‍💻 Author

**Manishaa Gurunathan**

- GitHub: [@Manishaa2408](https://github.com/Manishaa2408)
- LinkedIn: [Manishaa Gurunathan](https://www.linkedin.com/in/manishaa-gurunathan/)

---

⭐ If you found this project useful, consider giving it a star!
