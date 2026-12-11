# 🌱 Smart Irrigation System using ESP8266

An IoT-based Smart Irrigation System developed using ESP8266 (NodeMCU) that automates irrigation decisions using real-time soil moisture, temperature, humidity, rain detection, and weather forecast data.

## 📌 Project Overview

This system monitors environmental and soil conditions and automatically controls irrigation when required. It integrates sensors, cloud connectivity, weather forecasting, and a web dashboard to help conserve water and improve irrigation efficiency.

## 🚀 Features

- Real-time Soil Moisture Monitoring
- Temperature & Humidity Monitoring (DHT22)
- Rain Detection using Rain Sensor
- Automatic Irrigation Control
- Manual Control via Blynk App
- Weather Forecast Integration (OpenWeatherMap API)
- LCD Display Output
- Wi-Fi Enabled Web Dashboard
- Crop-specific Irrigation Profiles
- Water Conservation Logic
- Safety Controls for Pump Operation

## 🛠 Hardware Components

- ESP8266 NodeMCU
- Capacitive Soil Moisture Sensor
- DHT22 Sensor
- Rain Sensor
- 16x2 I2C LCD Display
- Relay Module
- LED/Fan (Pump Simulation)
- Breadboard
- Jumper Wires

## 💻 Software & Technologies

- Arduino IDE
- ESP8266 WiFi Library
- Blynk IoT Platform
- OpenWeatherMap API
- ArduinoJson
- DHT Sensor Library
- LiquidCrystal I2C Library

## ⚙️ Working Principle

1. Soil moisture sensor measures soil condition.
2. DHT22 reads temperature and humidity.
3. Rain sensor checks current
