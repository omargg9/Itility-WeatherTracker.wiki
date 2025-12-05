# API Reference

Complete API documentation for hooks, services, and utilities.

## Custom Hooks

### useWeather

Fetch current weather data for a location.

```typescript
const { data, isLoading, error } = useWeather(cityName: string);
```

**Returns:**
- `data`: Weather object or undefined
- `isLoading`: boolean
- `error`: Error object or null

**Example:**
```typescript
const { data: weather } = useWeather("London");
```

### useForecast

Fetch 5-day forecast data.

```typescript
const { data, isLoading } = useForecast(cityName: string);
```

### useAirQuality

Fetch air quality index data.

```typescript
const { data: aqi } = useAirQuality(lat: number, lon: number);
```

### useGeolocation

Get user's current geolocation.

```typescript
const { position, error, loading } = useGeolocation();
```

### useFavorites

Manage favorite locations.

```typescript
const {
  favorites,
  addFavorite,
  removeFavorite,
  isFavorite
} = useFavorites();
```

**Methods:**
- `addFavorite(location)` - Add to favorites
- `removeFavorite(locationId)` - Remove from favorites
- `isFavorite(locationId)` - Check if favorited

### useTheme

Manage theme state.

```typescript
const { theme, setTheme, toggleTheme } = useTheme();
```

**Values:**
- `theme`: 'light' | 'dark' | 'system'
- `setTheme(theme)` - Set theme
- `toggleTheme()` - Toggle between light/dark

## Services

### weatherService

API service for weather data.

```typescript
// Get current weather
const weather = await weatherService.getCurrentWeather(city);

// Get forecast
const forecast = await weatherService.getForecast(city);

// Get air quality
const aqi = await weatherService.getAirQuality(lat, lon);
```

### geocodingService

Geocoding and reverse geocoding.

```typescript
// Get coordinates from city name
const coords = await geocodingService.getCoordinates(city);

// Get city name from coordinates
const city = await geocodingService.reverseGeocode(lat, lon);
```

## Types

### WeatherData

```typescript
interface WeatherData {
  temp: number;
  feelsLike: number;
  humidity: number;
  pressure: number;
  windSpeed: number;
  windDirection: number;
  description: string;
  icon: string;
  visibility: number;
  sunrise: number;
  sunset: number;
}
```

### ForecastData

```typescript
interface ForecastData {
  list: ForecastItem[];
}

interface ForecastItem {
  dt: number;
  temp: {
    min: number;
    max: number;
  };
  weather: {
    main: string;
    description: string;
    icon: string;
  };
  pop: number; // Precipitation probability
}
```

### AQIData

```typescript
interface AQIData {
  aqi: number;
  components: {
    pm2_5: number;
    pm10: number;
    no2: number;
    o3: number;
    co: number;
    so2: number;
  };
}
```

## Utilities

### formatDate

```typescript
formatDate(timestamp: number, format?: string): string
```

### formatTemperature

```typescript
formatTemperature(temp: number, unit?: 'C' | 'F'): string
```

### getWeatherIcon

```typescript
getWeatherIcon(iconCode: string): string
```

### calculateAQILevel

```typescript
calculateAQILevel(aqi: number): {
  level: string;
  color: string;
  description: string;
}
```

---

**See also:**
- [Developer Guide](Developer-Guide)
- [Architecture](Architecture)
- [Component Library](Component-Library)
