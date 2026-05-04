# 🌦 Weather Tracking Dashboard (CLI)

## 📌 Overview

This project is a Python-based Weather Tracking Dashboard that fetches real-time weather data using an API and stores historical records for analysis.

## 🚀 Features

* Fetch real-time weather data (temperature, humidity, condition, wind speed)
* Search weather by city (case-insensitive)
* Store weather history in JSON format
* View past records
* Analyze temperature trends (min, max, average)
* Error handling for invalid input and API issues

## 🛠 Technologies Used

* Python
* OpenWeatherMap API
* JSON (for storage)

## ⚙️ Setup Instructions

1. Install dependencies:
   pip install requests

2. Add your API key in config.py:
   API_KEY = "your_api_key_here"

3. Run the program:
   python main.py

## 📊 Usage

* Select option 1 to fetch weather
* Save the data
* Use option 2 to view history
* Use option 3 to analyze data

## 📁 Data Storage

Weather data is stored in:
data/weather_history.json

## 🎯 Conclusion

This project demonstrates API integration, data storage, and analysis using Python in a real-world application.
