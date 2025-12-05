# History Tracking

Track and analyze weather data over time.

## Features

### Data Collection
- Automatic weather tracking
- Stores data in IndexedDB
- 1-year retention period
- Daily snapshots

### Visualization
- Temperature trend charts
- Precipitation graphs
- Historical comparisons
- Date range selection

### Data Points Tracked
- Temperature (min/max/avg)
- Precipitation
- Humidity
- Wind speed
- Pressure
- Weather conditions

## Using Weather History

1. **Navigate to History** tab
2. **Select location** from favorites
3. **Choose date range**
4. **View charts and trends**

### Date Range Selection

```typescript
<DateRangePicker 
  startDate={startDate}
  endDate={endDate}
  onChange={(start, end) => setDates(start, end)}
/>
```

### Chart Types

#### Temperature Trend
- Line chart
- Shows min/max/avg
- Daily granularity
- Up to 1 year range

#### Precipitation
- Bar chart
- Daily rainfall amounts
- Cumulative totals
- Drought/flood indicators

## Data Storage

### IndexedDB Schema

```typescript
interface WeatherHistory {
  id?: number;
  city: string;
  date: Date;
  temp: number;
  tempMin: number;
  tempMax: number;
  humidity: number;
  precipitation: number;
  conditions: string;
}
```

### Storage Limits
- **Max records**: ~1 year per location
- **Size**: ~1MB per location
- **Cleanup**: Auto-delete records >365 days

## Export Data

Export options:
- **CSV** - Spreadsheet format
- **JSON** - Raw data
- **Image** - Chart screenshot

## Data Privacy

- Stored locally only
- Not sent to servers
- Can be cleared anytime
- No tracking or analytics

## Component Usage

```typescript
<WeatherHistory 
  city="London"
  startDate={new Date('2025-01-01')}
  endDate={new Date('2025-12-31')}
/>
```

## Performance

- Indexed queries
- Lazy loading for large datasets
- Virtualized chart rendering
- Background cleanup

---

**See also:**
- [Feature Overview](Feature-Overview)
- [Component Library](Component-Library)
- [State Management](State-Management)
