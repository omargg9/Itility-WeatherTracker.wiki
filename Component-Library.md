# Component Library

Reusable React components in AI-WeatherTracker.

## Layout Components

### Header
Main navigation header with search, theme toggle, and language selector.

```typescript
<Header />
```

### Sidebar
Navigation sidebar with favorites list.

```typescript
<Sidebar />
```

## Weather Components

### WeatherCard
Display current weather information.

```typescript
<WeatherCard 
  weather={weatherData}
  isLoading={false}
  error={null}
/>
```

### ForecastDayCard
Single day forecast card.

```typescript
<ForecastDayCard 
  forecast={dayData}
  onClick={() => {}}
/>
```

### ForecastDisplay
5-day forecast grid.

```typescript
<ForecastDisplay city="London" />
```

### HourlyForecast
Hourly weather predictions.

```typescript
<HourlyForecast city="London" />
```

## Search & Location

### CitySearch
City search with autocomplete.

```typescript
<CitySearch 
  onCitySelect={(city) => {}}
  placeholder="Search city..."
/>
```

### FavoriteButton
Add/remove from favorites.

```typescript
<FavoriteButton 
  location={locationData}
  isFavorite={true}
/>
```

### FavoritesList
List of favorite locations.

```typescript
<FavoritesList 
  onLocationClick={(location) => {}}
/>
```

## Advanced Components

### AirQualityIndex
Display AQI with pollutant breakdown.

```typescript
<AirQualityIndex 
  lat={51.5074}
  lon={-0.1278}
/>
```

### WeatherMap
Interactive map with weather layers.

```typescript
<WeatherMap 
  center={[51.5074, -0.1278]}
  zoom={10}
/>
```

### LayerControl
Map layer toggle controls.

```typescript
<LayerControl 
  activeLayer="temp"
  onLayerChange={(layer) => {}}
/>
```

### WeatherHistory
Historical weather charts.

```typescript
<WeatherHistory 
  city="London"
  startDate={new Date()}
  endDate={new Date()}
/>
```

## UI Components

### ThemeToggle
Light/dark theme switcher.

```typescript
<ThemeToggle />
```

### LanguageSelector
Language selection dropdown.

```typescript
<LanguageSelector />
```

### LoadingSpinner
Loading state indicator.

```typescript
<LoadingSpinner size="md" />
```

### ErrorBoundary
Error handling wrapper.

```typescript
<ErrorBoundary>
  <YourComponent />
</ErrorBoundary>
```

## Utility Components

### ImageWithFallback
Image with fallback support.

```typescript
<ImageWithFallback 
  src="/weather-icon.png"
  fallback="/default-icon.png"
  alt="Weather"
/>
```

### WeatherBackground
Dynamic background based on weather.

```typescript
<WeatherBackground weather="rain" />
```

---

**See also:**
- [API Reference](API-Reference)
- [Developer Guide](Developer-Guide)
- [Architecture](Architecture)
