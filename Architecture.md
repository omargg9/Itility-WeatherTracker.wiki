# Architecture Overview

AI-WeatherTracker is built as a modern Single-Page Application (SPA) using React, TypeScript, and Vite.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Browser (Client)                      │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │          React Application (SPA)                   │ │
│  │                                                    │ │
│  │  ┌──────────────┐  ┌──────────────┐             │ │
│  │  │  Components  │  │   Context    │             │ │
│  │  │  (UI Layer)  │  │  (Global     │             │ │
│  │  │              │  │   State)     │             │ │
│  │  └──────────────┘  └──────────────┘             │ │
│  │                                                    │ │
│  │  ┌──────────────────────────────────────────┐    │ │
│  │  │      TanStack Query (Server State)       │    │ │
│  │  │  - Caching  - Refetching  - Mutations    │    │ │
│  │  └──────────────────────────────────────────┘    │ │
│  │                                                    │ │
│  │  ┌──────────────┐  ┌──────────────┐             │ │
│  │  │   Services   │  │  IndexedDB   │             │ │
│  │  │  (API Layer) │  │  (History)   │             │ │
│  │  └──────────────┘  └──────────────┘             │ │
│  └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │  OpenWeatherMap API    │
              │  - Current Weather     │
              │  - Forecasts           │
              │  - Air Quality         │
              │  - Geocoding           │
              └────────────────────────┘
```

## Technology Stack

### Core Framework
- **React 19.2** - UI library with latest concurrent features
- **TypeScript 5.3** - Type-safe JavaScript
- **Vite 6.0** - Build tool and dev server
- **React Router 7** - Client-side routing

### State Management
- **TanStack Query 5** - Server state (API caching, refetching)
- **React Context** - Global UI state (theme, favorites, language)
- **LocalStorage** - Persistent settings
- **IndexedDB** (via Dexie) - Weather history storage

### Styling & Animation
- **Tailwind CSS 4** - Utility-first CSS
- **Framer Motion 12** - Animation library
- **Lottie React** - JSON-based animations

### Data & APIs
- **Axios** - HTTP client
- **Zod** - Runtime type validation
- **date-fns** - Date manipulation

### Maps & Visualization
- **Leaflet** - Interactive maps
- **React Leaflet** - React wrapper for Leaflet
- **Recharts** - Chart library

### Testing
- **Vitest** - Unit testing
- **Testing Library** - Component testing
- **@vitest/coverage** - Code coverage

### Internationalization
- **i18next** - Translation framework
- **react-i18next** - React bindings
- **i18next-browser-languagedetector** - Auto language detection

---

## Project Structure

```
AI-WeatherTracker/
├── src/
│   ├── components/         # Reusable UI components
│   │   ├── map/           # Map-related components
│   │   ├── widgets/       # Weather widgets
│   │   └── ...
│   ├── context/           # React Context providers
│   │   ├── ThemeContext.tsx
│   │   └── FavoritesContext.tsx
│   ├── hooks/             # Custom React hooks
│   │   ├── useWeather.ts
│   │   ├── useForecast.ts
│   │   └── ...
│   ├── services/          # API service layer
│   │   ├── weatherService.ts
│   │   └── geocodingService.ts
│   ├── lib/               # Utility libraries
│   │   ├── db.ts          # IndexedDB setup
│   │   └── utils.ts
│   ├── types/             # TypeScript definitions
│   ├── i18n/              # Translation files
│   ├── pages/             # Route components
│   └── App.tsx            # Root component
├── public/                # Static assets
├── docs/                  # Documentation
└── tests/                 # Test files
```

---

## Data Flow

### Weather Data Fetching

```
User Action (Search City)
         │
         ▼
useWeather Hook (TanStack Query)
         │
         ▼
weatherService.getCurrentWeather()
         │
         ▼
Axios → OpenWeatherMap API
         │
         ▼
Response Validation (Zod)
         │
         ▼
TanStack Query Cache
         │
         ▼
Component Re-render with Data
```

### State Management Layers

1. **Local Component State** (`useState`)
   - UI interactions (modals, dropdowns)
   - Form inputs
   - Temporary data

2. **React Context**
   - Theme preference
   - Favorite locations
   - Language selection
   - User preferences

3. **TanStack Query Cache**
   - Weather data
   - Forecasts
   - Air quality
   - Geocoding results

4. **IndexedDB**
   - Weather history
   - Long-term data persistence

---

## Component Architecture

### Component Hierarchy

```
App
├── ThemeProvider
├── FavoritesProvider
├── QueryClientProvider
└── Router
    ├── HomePage
    │   ├── Header
    │   │   ├── CitySearch
    │   │   ├── ThemeToggle
    │   │   └── LanguageSelector
    │   ├── CurrentWeather
    │   │   ├── WeatherCard
    │   │   ├── DetailedMetrics
    │   │   └── AirQualityIndex
    │   ├── ForecastDisplay
    │   │   └── ForecastDayCard[]
    │   └── HourlyForecast
    ├── MapsPage
    │   ├── WeatherMap
    │   ├── LayerControl
    │   └── MapMarkers
    ├── HistoryPage
    │   ├── DateRangePicker
    │   └── HistoryChart
    └── WidgetsPage
        └── WidgetGrid
```

### Component Design Patterns

- **Container/Presentational** - Separation of logic and UI
- **Compound Components** - For complex UI patterns
- **Render Props** - For flexible composition
- **Custom Hooks** - Reusable stateful logic

---

## API Integration

### OpenWeatherMap API Endpoints

| Endpoint | Purpose | Cache Time |
|----------|---------|------------|
| `/weather` | Current weather | 10 minutes |
| `/forecast` | 5-day forecast | 30 minutes |
| `/forecast/hourly` | Hourly forecast | 15 minutes |
| `/air_pollution` | Air quality | 30 minutes |
| `/geo/1.0/direct` | Geocoding | 24 hours |

### Error Handling

- Network errors → Retry with exponential backoff
- API rate limits → Queue requests
- Invalid data → Fallback to cached data
- No internet → Display offline message

---

## Performance Optimizations

### Code Splitting
- Route-based splitting (React Router)
- Component lazy loading
- Dynamic imports for large libraries

### Caching Strategy
- TanStack Query automatic caching
- Stale-while-revalidate pattern
- Background data refetching
- Cache persistence to LocalStorage

### Rendering Optimizations
- React.memo for expensive components
- useMemo/useCallback for expensive computations
- Virtual scrolling for large lists
- Debounced search inputs

### Asset Optimization
- Image lazy loading
- Lottie animations on-demand
- CSS purging (Tailwind)
- Tree-shaking unused code

---

## Security Considerations

- API keys stored in environment variables
- No sensitive data in localStorage
- CSP headers (when deployed)
- Input sanitization
- HTTPS-only in production

---

## Build & Deployment

### Development Build
```bash
npm run dev  # Vite dev server with HMR
```

### Production Build
```bash
npm run build  # TypeScript check + Vite build
```

**Output:**
- Minified JS/CSS bundles
- Code-split chunks
- Optimized assets
- Source maps (optional)

### Deployment Targets
- **Vercel** (recommended) - Zero-config deployment
- **Netlify** - Alternative static hosting
- **GitHub Pages** - Free static hosting
- Any static file server

---

## Browser Support

| Browser | Minimum Version |
|---------|----------------|
| Chrome | 90+ |
| Firefox | 88+ |
| Safari | 14+ |
| Edge | 90+ |

**Features requiring modern browsers:**
- CSS Grid & Flexbox
- ES2020+ features
- Intersection Observer
- ResizeObserver
- IndexedDB

---

## Related Documentation

- **[Developer Guide](Developer-Guide)** - Development workflow
- **[API Reference](API-Reference)** - Complete API docs
- **[Component Library](Component-Library)** - Component documentation
- **[Testing Guide](Testing-Guide)** - Testing strategies

---

*For detailed architecture decisions, see [docs/architecture.md](https://github.com/omargg9/Itility-WeatherTracker/blob/main/docs/architecture.md) in the repository.*
