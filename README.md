# 🌦️ Weather App

A simple, responsive weather application built with vanilla HTML, CSS, and JavaScript. Enter any city name to instantly view its current temperature, humidity, and wind speed.

## Features

- 🔍 Search weather by city name
- 🌡️ Displays current temperature
- 💧 Shows humidity percentage
- 💨 Shows wind speed
- 🖼️ Dynamic weather icons based on conditions (clear, rain, clouds, etc.)
- ⚠️ Error handling for invalid city names
- 📱 Clean, responsive card-based UI

## Tech Stack

- **HTML5** – structure
- **CSS3** – styling and layout
- **JavaScript (Vanilla JS)** – DOM manipulation and API calls
- **[OpenWeatherMap API](https://openweathermap.org/api)** – live weather data

## Project Structure

```
Weather-App/
├── images/          # Weather icons and UI assets
├── index.html       # Main HTML structure
├── style.css         # Styling
└── app.js            # Weather fetch logic and DOM updates
```

## Getting Started

### Prerequisites

- A modern web browser
- A free API key from [OpenWeatherMap](https://openweathermap.org/api)

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/PrathameshBhosale01/Weather-App.git
   cd Weather-App
   ```

2. Open `app.js` and add your OpenWeatherMap API key:
   ```javascript
   const apiKey = "YOUR_API_KEY_HERE";
   ```

3. Open `index.html` in your browser (or use a Live Server extension in VS Code) to run the app.

## Usage

1. Type a city name into the search bar.
2. Press the search button .
3. View the current temperature, humidity, and wind speed for that city.
4. If the city name is invalid, an error message will be displayed.

## Screenshots

<img width="662" height="901" alt="image" src="https://github.com/user-attachments/assets/bd4c8d42-05f0-4bcc-ad65-7d793a38f82f" />


## Future Improvements

- 5-day forecast view
- Auto-detect user location via Geolocation API
- Search history / recently searched cities
- Dark mode toggle

## Author

**Prathamesh Bhosale**
- GitHub: [@PrathameshBhosale01](https://github.com/PrathameshBhosale01)

## License

This project is open source and available for learning purposes. Feel free to fork and customize it.
