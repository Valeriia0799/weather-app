# 🌤️ Weather App

A simple and stylish web application for checking real-time weather conditions anywhere in the world. Built with Vanilla JavaScript, HTML5, CSS3, and the OpenWeatherMap API.

## 🚀 Features

- 🌍 **Global Search** – Search for weather information in any city worldwide.
- 🌡️ **Metric Units** – Displays temperature in Celsius (°C) and wind speed in km/h.
- 🎨 **Dynamic Weather Icons** – Automatically changes weather icons based on current weather conditions such as Clear, Clouds, Rain, Drizzle, Mist, and Snow.
- ⚠️ **Error Handling** – Displays an "Invalid city name" message when a city cannot be found.

## 🛠️ Tech Stack

- **HTML5** – Application structure and semantic layout.
- **CSS3** – Styling, responsiveness, and visual design.
- **JavaScript (ES6+)** – DOM manipulation, event handling, and API integration using Fetch API and Async/Await.
- **OpenWeatherMap API** – Provides real-time weather data.

## 📦 Getting Started

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
cd YOUR_REPOSITORY_NAME
```

### Get an API Key

1. Create a free account on OpenWeatherMap.
2. Navigate to the **My API Keys** section.
3. Generate a new API key.

### Configure the Application

Open the `script.js` file and replace:

```javascript
const apiKey = "YOUR_API_KEY_HERE";
```

with your personal API key:

```javascript
const apiKey = "YOUR_ACTUAL_API_KEY";
```

### Run the Project

Open the `index.html` file in any modern web browser.

## 📁 Project Structure

```text
weather-app/
│
├── index.html
├── style.css
├── script.js
├── images/
│   ├── clear.png
│   ├── clouds.png
│   ├── rain.png
│   ├── drizzle.png
│   └── mist.png
└── README.md
```

## 📄 License

This project is open source and available under the MIT License.
