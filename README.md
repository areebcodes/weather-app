# Weather App

A simple weather application built with **HTML, CSS, and JavaScript** that fetches real-time weather data using the **OpenWeatherMap API**.

## Live Demo
https://areebcodes.github.io/weather-app/

## Features
- Search for any city
- Displays current temperature
- Displays humidity
- Displays wind speed
- Weather icon changes based on conditions
- Responsive card-style UI

## Technologies Used
- HTML
- CSS
- JavaScript
- OpenWeatherMap API

## How It Works
1. The user enters a city name in the search bar.
2. The app sends a request to the OpenWeatherMap API using `fetch()`.
3. The API returns weather data in JSON format.
4. JavaScript updates the webpage dynamically with:
   - Temperature
   - Humidity
   - Wind speed
   - Weather icon

## Running the Project Locally

1. Clone the repository

```
git clone https://github.com/areebcodes/weather-app.git
```

2. Open the project folder.

3. Open `index.html` in your browser.

No installation or build tools are required.

## API Setup
This project uses the OpenWeatherMap API.

To use your own API key:

1. Go to https://openweathermap.org/api
2. Create a free account
3. Generate an API key
4. Replace the `apiKey` value in `script.js`

Example:

```javascript
const apiKey = "YOUR_API_KEY";
```

## Project Structure

```
weather-app
│
├── index.html
├── style.css
├── script.js
├── images/
└── README.md
```

## Future Improvements
- Show error message for invalid city
- Add loading indicator
- Allow searching with the Enter key
- Improve mobile responsiveness
