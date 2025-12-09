🌦️ Weather App

A simple and clean React-based Weather Application that allows users to search for weather conditions of any city using live API data. The app displays temperature, humidity, min/max temperature, weather description, and changes the background image + icon based on weather conditions.

![Weather App Screenshot]('/Users/aditya/Desktop/Screenshot 2025-12-09 at 23.41.56.png')
<img width="1512" height="907" alt="Screenshot 2025-12-09 at 23 41 56" src="https://github.com/user-attachments/assets/cbb2e6a9-4729-4b37-b81f-df0d0f8378ce" />


🚀 Features

Search weather by city
Dynamic weather cards using Material UI
Auto-changing background image depending on temperature/humidity
Weather icons update automatically (sunny, cold, thunderstorm)
Clean UI using MUI Card components


🛠️ Tech Stack

React.js
Material UI (MUI)
OpenWeatherMap API
CSS for custom styling

git clone https://github.com/Userunknown84/Weather-Project.git
cd weather-app


npm install

3️⃣ Add your API key

Get your API key from https://openweathermap.org/api

Inside SearchBox.jsx, replace with your key: const API_KEY = "YOUR_API_KEY";

4️⃣ Run the project
npm start

The app will run at 👉 http://localhost:5173

🎨Dynamic Weather Logic


image={
  info.humidity > 80 ? RAIN_URL :
  info.temp > 15 ? HOT_URL : COLD_URL
}

icon={
  info.humidity > 80 ? <ThunderstormIcon /> :
  info.temp > 15 ? <SunnyIcon /> : <AcUnitIcon />
}



🤝 Contributing

Pull requests are welcome! If you find a bug or want a new feature, feel free to open an issue.


