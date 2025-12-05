# State Management

State management patterns in AI-WeatherTracker.

## State Management Layers

### 1. Local Component State
For UI-only state within a single component.

```typescript
const [isOpen, setIsOpen] = useState(false);
const [inputValue, setInputValue] = useState('');
```

**Use for:**
- Modal open/close
- Form inputs
- UI toggles
- Temporary data

### 2. React Context
For global UI state shared across components.

```typescript
const ThemeContext = createContext();

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}
```

**Current Contexts:**
- `ThemeContext` - Light/dark mode
- `FavoritesContext` - Favorite locations
- `LanguageContext` - i18n language selection

**Use for:**
- Theme preferences
- User settings
- Authentication state
- App-wide UI state

### 3. TanStack Query
For server state and data fetching.

```typescript
const { data, isLoading, error } = useQuery({
  queryKey: ['weather', city],
  queryFn: () => weatherService.getCurrentWeather(city),
  staleTime: 10 * 60 * 1000, // 10 minutes
});
```

**Use for:**
- API data
- Weather information
- Forecasts
- Air quality data
- Any server-fetched data

**Benefits:**
- Automatic caching
- Background refetching
- Loading/error states
- Request deduplication
- Optimistic updates

### 4. LocalStorage
For persistent client-side data.

```typescript
localStorage.setItem('theme', 'dark');
const theme = localStorage.getItem('theme');
```

**Current Usage:**
- Theme preference
- Favorite locations
- Language selection
- User preferences

### 5. IndexedDB
For large structured data.

```typescript
import { db } from './lib/db';

await db.weatherHistory.add({
  city: 'London',
  date: new Date(),
  temp: 20,
});
```

**Current Usage:**
- Weather history (1 year)
- Large datasets
- Offline support

## State Flow

```
User Action
    ↓
Component Event Handler
    ↓
State Update (useState/Context/Query)
    ↓
Component Re-render
    ↓
UI Update
```

## Context Providers Structure

```typescript
<QueryClientProvider>
  <ThemeProvider>
    <FavoritesProvider>
      <LanguageProvider>
        <App />
      </LanguageProvider>
    </FavoritesProvider>
  </ThemeProvider>
</QueryClientProvider>
```

## Custom Hooks

### useWeather
```typescript
function useWeather(city: string) {
  return useQuery({
    queryKey: ['weather', city],
    queryFn: () => weatherService.getCurrentWeather(city),
  });
}
```

### useFavorites
```typescript
function useFavorites() {
  const [favorites, setFavorites] = useState([]);
  
  const addFavorite = useCallback((location) => {
    setFavorites(prev => [...prev, location]);
  }, []);
  
  return { favorites, addFavorite };
}
```

### useTheme
```typescript
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be within ThemeProvider');
  return context;
}
```

## Best Practices

### Do's ✅
- Keep state close to where it's used
- Use Context for truly global state
- Use TanStack Query for server data
- Memoize expensive calculations
- Use custom hooks for logic reuse

### Don'ts ❌
- Don't put everything in Context
- Don't mix server and client state
- Don't store API data in useState
- Don't ignore stale data
- Don't over-optimize prematurely

## State Persistence

### Theme
```typescript
useEffect(() => {
  localStorage.setItem('theme', theme);
}, [theme]);
```

### Favorites
```typescript
useEffect(() => {
  localStorage.setItem('favorites', JSON.stringify(favorites));
}, [favorites]);
```

## Debugging

### React DevTools
- View component tree
- Inspect context values
- Track re-renders

### TanStack Query DevTools
```typescript
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

<ReactQueryDevtools initialIsOpen={false} />
```

---

**See also:**
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Performance](Performance)
