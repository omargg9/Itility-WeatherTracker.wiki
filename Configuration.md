# Configuration

Learn how to configure AI-WeatherTracker for your needs.

## Environment Variables

Create a `.env` file in the project root:

```env
# Required: OpenWeatherMap API Key
VITE_OPENWEATHER_API_KEY=your_api_key_here
```

### Getting an API Key

1. Visit [OpenWeatherMap](https://openweathermap.org/api)
2. Create a free account
3. Go to API Keys section
4. Generate a new key
5. Copy and paste into `.env`

**API Limits (Free Tier):**
- 60 calls/minute
- 1,000,000 calls/month
- Current weather & 5-day forecast included

## Default Settings

The app uses sensible defaults:
- Temperature: Metric (Celsius)
- Language: Auto-detect from browser
- Theme: System preference
- Max favorites: 10 locations

## Customization

Edit `src/lib/constants.ts` to change defaults:

```typescript
export const APP_CONFIG = {
  MAX_FAVORITES: 10,
  WEATHER_CACHE: 10 * 60 * 1000,      // 10 minutes
  FORECAST_CACHE: 30 * 60 * 1000,     // 30 minutes
};
```

## Available Languages

- English (en)
- Spanish (es)
- French (fr)
- German (de)

More languages can be added in `src/i18n/locales/`

---

**Related:**
- [Installation Guide](Installation-Guide)
- [Developer Guide](Developer-Guide)
- [Architecture](Architecture)
