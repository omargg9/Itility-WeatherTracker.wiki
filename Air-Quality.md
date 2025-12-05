# Air Quality

Air Quality Index monitoring and health recommendations.

## Features

### Real-Time AQI
- Live air quality data
- Updated every 30 minutes
- Color-coded severity levels
- Health impact warnings

### Pollutant Breakdown
- **PM2.5** - Fine particles
- **PM10** - Coarse particles
- **NO2** - Nitrogen dioxide
- **O3** - Ozone
- **CO** - Carbon monoxide
- **SO2** - Sulfur dioxide

## AQI Scale

| AQI | Level | Color | Health Impact |
|-----|-------|-------|---------------|
| 0-50 | Good | Green | Minimal |
| 51-100 | Moderate | Yellow | Acceptable |
| 101-150 | Unhealthy for Sensitive | Orange | Sensitive groups affected |
| 151-200 | Unhealthy | Red | Everyone affected |
| 201-300 | Very Unhealthy | Purple | Serious health effects |
| 301+ | Hazardous | Maroon | Emergency conditions |

## Health Recommendations

### Good (0-50)
- Air quality is satisfactory
- No restrictions on outdoor activities
- Ideal for exercise

### Moderate (51-100)
- Acceptable air quality
- Unusually sensitive people should limit prolonged outdoor exertion

### Unhealthy for Sensitive (101-150)
- Sensitive groups: reduce prolonged outdoor exertion
- General public: safe for normal activities

### Unhealthy (151-200)
- Everyone: reduce prolonged outdoor exertion
- Sensitive groups: avoid prolonged outdoor exertion

### Very Unhealthy (201-300)
- Everyone: avoid prolonged outdoor exertion
- Sensitive groups: stay indoors

### Hazardous (301+)
- Everyone: avoid all outdoor exertion
- Stay indoors with air filtration

## Component Usage

```typescript
import { AirQualityIndex } from '@/components/AirQualityIndex';

<AirQualityIndex 
  lat={51.5074}
  lon={-0.1278}
/>
```

## Data Source

Air quality data provided by [OpenWeatherMap Air Pollution API](https://openweathermap.org/api/air-pollution).

---

**See also:**
- [Feature Overview](Feature-Overview)
- [API Reference](API-Reference)
