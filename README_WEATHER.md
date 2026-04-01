# Weather Trend Planner

A lightweight React web application that helps users analyze upcoming weather trends and determine the best day for outdoor activities.

## Features

- **City Search**: Enter any city name to get weather forecasts
- **Current Weather Display**: View current temperature, condition, humidity, and wind speed
- **Temperature Trend Chart**: Visualize 5-7 day temperature forecasts with an interactive line chart
- **Smart Insights**: Get activity recommendations and weather warnings
  - Best day for outdoor activities
  - Rain warnings (>60% probability)
  - Heat warnings (>35°C)
  - Cold warnings (<5°C)

## Tech Stack

- **React** 19.2.4
- **Chart.js** 4.4.0 with react-chartjs-2
- **OpenWeatherMap API** for weather data
- **CSS3** for styling

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

This will install:
- React and React DOM
- Chart.js and react-chartjs-2 for charting
- React Scripts for development

### 2. Get API Key

1. Visit [OpenWeatherMap API](https://openweathermap.org/api)
2. Sign up for a free account
3. Get your API key from the dashboard
4. Ensure you have access to the 5-Day Forecast API

### 3. Configure API Key

Edit `src/utils/weatherApi.js` and replace `YOUR_API_KEY_HERE` with your actual API key:

```javascript
const API_KEY = 'your_actual_api_key_here';
```

**IMPORTANT**: Keep your API key secure and never commit it to version control.

### 4. Start Development Server

```bash
npm start
```

The application will automatically open at `http://localhost:3000`

## Project Structure

```
weather-trend-planner/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── SearchBar.js         # City search input component
│   │   ├── SearchBar.css
│   │   ├── WeatherDisplay.js    # Current weather display
│   │   ├── WeatherDisplay.css
│   │   ├── TrendChart.js        # Temperature trend chart
│   │   ├── TrendChart.css
│   │   ├── Insight.js           # Activity recommendation
│   │   └── Insight.css
│   ├── utils/
│   │   └── weatherApi.js        # API integration logic
│   ├── App.js                   # Main app component
│   ├── App.css
│   ├── index.js
│   └── index.css
├── .gitignore
├── package.json
└── README.md
```

## Component Descriptions

### SearchBar
- Input field for city name
- Search button to fetch weather data
- Loading state management
- Clears input after search

### WeatherDisplay
- Shows current city, temperature, and weather condition
- Displays humidity and wind speed
- Weather emoji icons for visual representation
- Shows "feels like" temperature

### TrendChart
- Line chart showing temperature trends over 5-7 days
- Built with Chart.js and react-chartjs-2
- Interactive points with hoverable tooltips
- Responsive design

### Insight
- Generates smart activity recommendations
- Shows warnings for extreme weather
- Highlights best day for outdoor activities
- Icons for different insight types

## API Integration

The app integrates with the OpenWeatherMap 5-Day Forecast API:
- Fetches weather data every 3 hours
- Processes data to calculate daily averages
- Handles errors gracefully with user-friendly messages
- Validates API key and city name

### Weather Insight Logic

- **Best Day**: Lowest rain probability and temperature closest to 20°C
- **Rain Warning**: Rain probability > 60%
- **Heat Warning**: Temperature > 35°C
- **Cold Warning**: Temperature < 5°C

## Available Scripts

```bash
npm start      # Run development server (http://localhost:3000)
npm build      # Build for production
npm test       # Run tests
npm eject      # Eject from create-react-app (cannot be undone)
```

## Error Handling

The application handles the following errors gracefully:
- **404 - City not found**: User-friendly message suggesting to check the city name
- **401 - Invalid API key**: Message to check API configuration
- **Network errors**: Displayed as error message in the UI

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (responsive design)

## Responsive Design

The application is fully responsive and works on:
- Desktop (1200px and above)
- Tablet (768px - 1200px)
- Mobile (below 768px)

## Future Enhancements

- Weather alerts via notifications
- Multiple city comparison
- Weather history tracking
- Save favorite cities
- Dark mode theme
- Mobile app version (React Native)

## License

MIT
