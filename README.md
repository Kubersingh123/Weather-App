# Weather API App

A simple and elegant weather application that provides real-time weather information for any city worldwide.

## Features

- **City Search**: Enter any city name to get current weather data
- **Real-time Data**: Fetches live weather information from OpenWeatherMap API
- **Weather Details**: Displays temperature, humidity, and wind speed
- **Dynamic Icons**: Shows appropriate weather icons based on conditions
- **Error Handling**: Displays error message for invalid city names
- **Responsive Design**: Works on different screen sizes

## Technologies Used

- **HTML5**: Structure and content
- **CSS3**: Styling and layout
- **JavaScript (ES6)**: API integration and interactivity
- **OpenWeatherMap API**: Weather data source

## Setup and Installation

1. **Clone or Download** the project files to your local machine

2. **API Key Setup**:
   - The app uses OpenWeatherMap API
   - The API key is already configured in the code
   - For production use, consider getting your own free API key from [OpenWeatherMap](https://openweathermap.org/api)

3. **Running the App**:
   - Simply open `index.html` in any modern web browser
   - No server or build process required

## Usage

1. Open the application in your web browser
2. Enter a city name in the search box
3. Click the search button or press Enter
4. View the current weather information including:
   - Temperature in Celsius
   - Humidity percentage
   - Wind speed in km/h
   - Weather condition icon

## File Structure

```
WeatherAPI_App/
├── index.html          # Main HTML file with embedded JavaScript
├── style.css           # CSS styles for the application
└── images/             # Weather icons and assets
    ├── clear.png
    ├── clouds.png
    ├── drizzle.png
    ├── humidity.png
    ├── mist.png
    ├── rain.png
    ├── search.png
    ├── snow.png
    └── wind.png
```

## API Integration

The app integrates with OpenWeatherMap's Current Weather API:
- Endpoint: `https://api.openweathermap.org/data/2.5/weather`
- Units: Metric (Celsius)
- Data retrieved: Temperature, humidity, wind speed, weather conditions

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Contributing

Feel free to fork this project and submit pull requests for improvements.

## License

This project is open source and available under the [MIT License](LICENSE).