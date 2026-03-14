# ⛅ Aether Weather App

A full-stack weather application with a **React + Material UI** frontend and a **Strapi** backend that caches weather data in SQLite before hitting the OpenWeatherMap API.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                React Frontend (port 3000)            │
│         Material UI  •  Glassmorphism Dark UI        │
└─────────────────────┬───────────────────────────────┘
                      │ GET /api/weather?location=...
                      ▼
┌─────────────────────────────────────────────────────┐
│              Strapi Backend (port 1337)              │
│                                                      │
│  1. Check SQLite DB cache (weather_caches table)     │
│     ├─ Cache HIT  (<30 min old) → return from DB ✅  │
│     └─ Cache MISS / STALE → fetch from OWM API ↓    │
│                                                      │
│  2. Call OpenWeatherMap API (current + 5-day)        │
│  3. Save/update cache in SQLite                      │
│  4. Return data to frontend                          │
└─────────────────────┬───────────────────────────────┘
                      │ (only if cache stale/missing)
                      ▼
┌─────────────────────────────────────────────────────┐
│         OpenWeatherMap API (Free tier)               │
│    api.openweathermap.org/data/2.5/weather           │
│    api.openweathermap.org/data/2.5/forecast          │
└─────────────────────────────────────────────────────┘
```

## Features

- 🔍 **Search any city** worldwide
- ⚡ **Smart caching** — Strapi stores weather data for 30 minutes; shows badge indicating "Cache" vs "Live"
- 📅 **5-day forecast** with daily min/max temperatures
- 💨 **Detailed stats**: Humidity, Wind Speed/Direction, Pressure, Visibility
- 🌅 Sunrise & sunset times
- 🕓 **Recent searches** dropdown with previously searched cities
- 🎨 **Dynamic backgrounds** — gradient changes based on weather condition
- 🌙 Floating weather icon animation
- 📱 Fully responsive

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/weather?location=London` | Get weather (cache or live) |
| GET | `/api/weather/recent?limit=8` | Recently searched cities |
| GET | `/api/weather/cache-stats` | Cache statistics |

## Quick Start

### Prerequisites
- Node.js 18–22
- npm 6+

### 1. Run the setup script
```bash
node setup.js
```

### 2. Get a free OpenWeatherMap API key
1. Sign up at [openweathermap.org](https://openweathermap.org/api)
2. Go to **API Keys** in your account
3. Copy your key (wait ~10 min for activation)
4. Add it to `backend/.env`:
```
OPENWEATHER_API_KEY=your_key_here
```

### 3. Install dependencies
```bash
npm run install:all
```

### 4. Start the backend
```bash
npm run dev:backend
# Strapi runs at http://localhost:1337
# Admin panel: http://localhost:1337/admin
```

> First launch: Strapi will ask you to create an admin user in the browser.

### 5. Start the frontend
```bash
npm run dev:frontend
# React app runs at http://localhost:3000
```

## Project Structure

```
weather-app/
├── backend/                    # Strapi 4 project
│   ├── config/
│   │   ├── database.js         # SQLite config
│   │   ├── middlewares.js      # CORS config
│   │   ├── plugins.js
│   │   └── server.js
│   └── src/
│       ├── api/weather/
│       │   ├── content-types/
│       │   │   └── weather-cache/schema.json  # DB schema
│       │   ├── controllers/weather.js          # Route handlers
│       │   ├── routes/weather.js               # Custom routes
│       │   └── services/weather.js             # Business logic + caching
│       └── index.js
│
├── frontend/                   # React + Vite project
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── SearchBar.jsx        # Search with recent suggestions
│   │   │   ├── WeatherCard.jsx      # Main temperature/condition card
│   │   │   ├── WeatherStats.jsx     # Humidity/Wind/Pressure/Visibility
│   │   │   ├── ForecastStrip.jsx    # 5-day forecast
│   │   │   ├── CacheBanner.jsx      # Shows if data came from cache
│   │   │   └── WeatherSkeleton.jsx  # Loading placeholder
│   │   ├── hooks/
│   │   │   └── useWeather.js        # API calls to Strapi
│   │   ├── theme/
│   │   │   └── index.js             # MUI dark theme
│   │   ├── utils/
│   │   │   └── weatherUtils.js      # Formatters + helpers
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   └── vite.config.js          # Proxies /api → :1337
│
├── setup.js                    # Auto-generates .env files
├── package.json                # Monorepo scripts
└── README.md
```

## Cache Logic (backend/src/api/weather/services/weather.js)

```
getWeather(location)
    │
    ├── Query DB: SELECT * FROM weather_caches WHERE location = ?
    │       │
    │       ├── Found + age < 30 min  →  return { ...data, source: 'cache' }
    │       │
    │       └── Not found OR age >= 30 min
    │               │
    │               ├── Call OWM /weather (current)
    │               ├── Call OWM /forecast (5-day, 3h intervals → grouped by day)
    │               ├── INSERT or UPDATE weather_caches
    │               └── return { ...data, source: 'api' }
```

## Environment Variables

### Backend (`backend/.env`)
| Variable | Description |
|----------|-------------|
| `OPENWEATHER_API_KEY` | **Required.** Free key from openweathermap.org |
| `PORT` | Strapi port (default: 1337) |
| `DATABASE_FILENAME` | SQLite file path (default: .tmp/data.db) |
| `APP_KEYS` | Strapi app keys (auto-generated by setup.js) |

### Frontend (`frontend/.env`)
| Variable | Description |
|----------|-------------|
| `VITE_STRAPI_URL` | Strapi base URL (default: http://localhost:1337) |

## Customization

**Cache duration**: Edit `CACHE_DURATION_MINUTES` in `backend/src/api/weather/services/weather.js`

**Units**: Change `units: 'metric'` to `units: 'imperial'` in the service file for Fahrenheit.

**Theme**: Edit `frontend/src/theme/index.js` to customize colors, fonts, and MUI component overrides.
