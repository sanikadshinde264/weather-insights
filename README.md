# 🌦️ Weather Insights

## 🔎 Project Overview

Weather Insights is a responsive, single-page React application that shows current weather for any city or your current location. It fetches data from the OpenWeatherMap API and presents it on a clean, distraction-free weather card with an animated temperature graph.

## ✨ Features

- 🔍 Search weather by city name
- 📍 Get weather for your current location using browser geolocation
- 🌡️ View temperature, feels-like, high/low, description and condition icon
- 💧 View humidity, wind speed and pressure
- 📊 Animated SVG temperature graph (simulated movement around the current temperature)
- ⏳ Loading spinner and inline error messages
- 📱 Responsive, image-backed interface

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| ⚛️ React 19 (Create React App) | Frontend framework |
| ⚡ JavaScript (ES6+) | Application logic |
| 🌐 HTML5 and 🎨 CSS3 | Structure and styling |
| 📊 SVG | Custom temperature graph |
| 🔗 Fetch API | Data fetching |
| ☁️ OpenWeatherMap API | Weather data |
| 📍 Geolocation API | Current location |

## 📁 Project Structure

```text
weather-insights/
├── public/
│   ├── favicon.ico
│   ├── index.html
│   ├── logo192.png
│   ├── logo512.png
│   ├── manifest.json
│   └── robots.txt
├── screenshots/              # Application screenshots
├── src/
│   ├── components/
│   │   ├── weather.js        # Weather card
│   │   └── RealtimeGraph.js  # Animated temperature graph
│   ├── images/
│   │   └── background.jpg
│   ├── App.js                # Search, geolocation and fetch logic
│   ├── App.css
│   ├── index.js
│   ├── index.css
│   ├── App.test.js
│   ├── setupTests.js
│   └── reportWebVitals.js
├── package.json
├── package-lock.json
└── README.md
```

## 💻 Installation and Setup

### Requirements

- Node.js 18 or later
- npm
- Git
- A free OpenWeatherMap API key

### Steps

1. Clone the repository:

```bash
git clone https://github.com/sanikadshinde264/weather-insights.git
cd weather-insights
```

2. Install dependencies:

```bash
npm install
```

3. Open `src/App.js` and replace the placeholder with your API key:

```js
const API_KEY = "YOUR API_KEY_HERE";
```

## ▶️ How to Run the Project

Start the development server:

```bash
npm start
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

## 📸 Screenshots

### Home Screen

![Weather Insights home screen](screenshots/home.png)

### Weather Result

![Weather details and temperature graph](screenshots/result.png)

## 🚀 Live Demo

Coming soon.

## 🔮 Future Enhancements

- Move the API key into a `.env` file
- Add hourly and daily forecasts
- Use real forecast or historical data in the temperature graph
- Add °C / °F toggle
- Add recent search history
- Add dark mode

## 👤 Author

**Sanika Shinde**

- 📧 **Email:** [sanikadshinde264@gmail.com](mailto:sanikadshinde264@gmail.com)
- 💼 **LinkedIn:** [linkedin.com/in/sanikadshinde264](https://www.linkedin.com/in/sanikadshinde264)
- 🐙 **GitHub:** [github.com/sanikadshinde264](https://github.com/sanikadshinde264)

---
 
⭐ Thank you for visiting my repository!
