# Weather Maps

Interactive weather maps with multiple data layers.

## Features

### Map Layers

#### Temperature
- Real-time temperature overlay
- Color-coded temperature zones
- Updated every 10 minutes

#### Precipitation
- Rainfall intensity
- Snow coverage
- Precipitation forecasts

#### Clouds
- Cloud coverage percentage
- Cloud types
- Real-time satellite data

#### Wind
- Wind speed and direction
- Wind patterns visualization
- Animated wind flow

### Interactive Controls

- **Pan** - Drag to move
- **Zoom** - Scroll or pinch
- **Click** - Location details
- **Layer Toggle** - Switch between layers

## Using the Map

1. **Navigate to Maps** section
2. **Choose a layer** from controls
3. **Pan and zoom** to explore
4. **Click markers** for location details

### Layer Controls

```typescript
<LayerControl 
  activeLayer="temp"
  onLayerChange={(layer) => setLayer(layer)}
/>
```

**Available layers:**
- `temp` - Temperature
- `precipitation` - Rainfall
- `clouds` - Cloud coverage
- `wind` - Wind patterns
- `null` - Clear all layers

## Map Configuration

### Default Settings
- **Center**: User's location or London
- **Zoom**: 10
- **Max Zoom**: 18
- **Min Zoom**: 3

### Customization

```typescript
<WeatherMap 
  center={[51.5074, -0.1278]}
  zoom={10}
  layers={['temp', 'precipitation']}
/>
```

## Technology

Built with:
- **Leaflet** - Map library
- **React Leaflet** - React integration
- **OpenStreetMap** - Base map tiles
- **OpenWeatherMap** - Weather data tiles

## Performance

- Tiles cached automatically
- Lazy loading for off-screen tiles
- Optimized for mobile devices
- Smooth animations

## Mobile Support

- Touch gestures (pinch, pan)
- Responsive controls
- Optimized tile loading
- Reduced motion option

---

**See also:**
- [Feature Overview](Feature-Overview)
- [Component Library](Component-Library)
- [Performance](Performance)
