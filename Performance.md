# Performance

Performance optimization guide for AI-WeatherTracker.

## Performance Metrics

### Target Metrics
- **First Contentful Paint:** <1.5s
- **Largest Contentful Paint:** <2.5s
- **Time to Interactive:** <3.5s
- **Cumulative Layout Shift:** <0.1
- **Bundle Size:** <200KB (gzipped)

## Code Splitting

### Route-Based Splitting

```typescript
const HomePage = lazy(() => import('./pages/HomePage'));
const MapsPage = lazy(() => import('./pages/MapsPage'));
const HistoryPage = lazy(() => import('./pages/HistoryPage'));
```

### Component Lazy Loading

```typescript
const WeatherMap = lazy(() => import('./components/WeatherMap'));
```

## Caching Strategy

### TanStack Query Configuration

```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 10 * 60 * 1000,    // 10 min
      cacheTime: 30 * 60 * 1000,     // 30 min
      refetchOnWindowFocus: true,
      retry: 2,
    },
  },
});
```

### Cache Times
- **Weather:** 10 minutes
- **Forecast:** 30 minutes
- **AQI:** 30 minutes
- **Geocoding:** 24 hours

## React Optimization

### Memoization

```typescript
const MemoizedComponent = memo(WeatherCard);

const value = useMemo(() => 
  expensiveCalculation(data), 
  [data]
);

const callback = useCallback(() => {
  handleClick();
}, [dependency]);
```

### Virtualization

For large lists, use virtual scrolling:
```typescript
import { FixedSizeList } from 'react-window';
```

## Asset Optimization

### Images
- Use WebP format
- Lazy load images
- Responsive images
- Compress before upload

### Animations
- Use CSS transforms
- Prefer `transform` and `opacity`
- Use `will-change` sparingly
- Reduce motion option

## Bundle Optimization

### Code Splitting Configuration

```javascript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendor': ['react', 'react-dom'],
          'query-vendor': ['@tanstack/react-query'],
          'map-vendor': ['leaflet', 'react-leaflet'],
        },
      },
    },
  },
});
```

### Tree Shaking
- Import only what you need
- Use named imports
- Avoid default exports for libraries

## Network Optimization

### API Optimization
- Request batching
- Debounce search inputs
- Cancel stale requests
- Use HTTP/2

### Prefetching

```typescript
queryClient.prefetchQuery({
  queryKey: ['weather', city],
  queryFn: () => getWeather(city),
});
```

## Monitoring

### Lighthouse Audits
```bash
npm i -g lighthouse
lighthouse http://localhost:5173 --view
```

### Bundle Analysis
```bash
npm run build
npx vite-bundle-analyzer
```

### Performance API

```typescript
const perfData = performance.getEntriesByType('navigation');
```

## Best Practices

### Do's ✅
- Code split routes
- Lazy load heavy components
- Memoize expensive calculations
- Use production builds
- Enable compression
- Optimize images

### Don'ts ❌
- Don't load everything upfront
- Don't ignore bundle size
- Don't skip lazy loading
- Don't use blocking scripts
- Don't ignore Lighthouse scores

## Performance Checklist

- [ ] Code splitting enabled
- [ ] Images optimized
- [ ] Lazy loading implemented
- [ ] Caching configured
- [ ] Bundle analyzed
- [ ] Lighthouse score >90
- [ ] Production build tested

---

**See also:**
- [Architecture](Architecture)
- [Developer Guide](Developer-Guide)
- [Testing Guide](Testing-Guide)
