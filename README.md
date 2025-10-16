# 🌍 EcoShield

**Map-first AI safety platform** that fuses **NASA satellite data** with **generative AI** to deliver real-time, location-specific hazard assessments and actionable safety guidance.

---

## 🎥 Project Demonstration  
**Demo Video:** [https://www.youtube.com/watch?v=wo_oOQ4vmV4](https://www.youtube.com/watch?v=wo_oOQ4vmV4)

---

## 🧭 Summary

EcoShield is a map-first safety platform that combines **NASA’s satellite datasets** with **advanced AI models** to assess environmental risks in real time.

Users select a location on the map, and EcoShield ingests remote-sensing data, processes it with AI for **multi-layer hazard analysis**, and returns clear insights — such as **flood**, **landslide**, **drought**, or **fire** risks.  
Users then describe their **planned activity** (e.g., hiking, traveling, opening a café), and the system responds with personalized recommendations:  
- ✅ whether it’s safe,  
- 🗺️ safer nearby destinations,  
- 🧍 step-by-step safety actions.

By translating complex NASA data into **human, context-aware guidance**, EcoShield helps people and communities **reduce risk and respond smarter** during climate-driven events.

---

## ⚡ Key Features

- 🗺️ **Interactive Map UI** — explore any area and view AI-analyzed environmental risks.  
- 🌦️ **Real NASA Data** — powered by the [NASA POWER API](https://power.larc.nasa.gov/).  
- 🧠 **AI Risk Reasoning** — Gemini + OpenRouter models transform raw data into actionable insights.  
- 💬 **Activity-Aware Advice** — get “should I go?” and “what should I do?” recommendations.  
- 🤖 **Telegram Bot** — send your location to receive instant risk predictions.  
- 🔔 **Automatic Alerts** — cron job watches NASA data and pushes alerts when risk increases.  
- 🧭 **Safe-Zone Suggestions** — highlights nearby safer spots or routes in case of danger.

---

## 🧩 Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | React |
| **Backend** | Node.js |
| **AI Models** | Gemini API, OpenRouter |
| **Data Source** | NASA POWER API |
| **Bot & Alerts** | Telegram Bot API, Cron Jobs |
| **Presentation Tools** | Gamma AI, ChatGPT (research & optimization) |

---

## 🧠 How It Works

1. **User selects a location** on the map.  
2. **Backend** queries the NASA POWER API for recent climate metrics (temperature, humidity, wind, precipitation, etc.).  
3. **Risk metrics** are derived (e.g., flood or drought probability).  
4. **AI models** analyze multi-factor data to generate hazard probabilities and natural-language reasoning.  
5. **User input** (“I want to hike here”) refines the analysis for activity-based recommendations.  
6. **Results** are displayed in the web app and Telegram bot, and alerts are sent if danger rises.

---

## 🌐 Example API Endpoints

### `GET /api/risk?lat={lat}&lon={lon}`
Returns hazard probabilities and indicators for a given coordinate.

```json
{
  "location": {"lat": 35.123, "lon": -120.456},
  "timestamp": "2025-10-15T12:00:00Z",
  "hazards": {
    "flood": {"probability": 0.23, "score": 23},
    "landslide": {"probability": 0.05, "score": 5}
  },
  "indicators": {
    "precip_24h": 12.3,
    "soil_moisture_proxy": 0.8
  }
}
