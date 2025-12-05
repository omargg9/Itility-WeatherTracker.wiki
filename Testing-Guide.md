# Testing Guide

Testing strategies and best practices for AI-WeatherTracker.

## Running Tests

```bash
npm test              # Run all tests
npm run test:ui       # Visual test interface
npm run test:coverage # Generate coverage report
npm run test:watch    # Watch mode for development
npm run test:run      # Run once (CI mode)
```

## Test Structure

```
src/
├── components/
│   ├── WeatherCard.tsx
│   └── WeatherCard.test.tsx
├── hooks/
│   ├── useWeather.ts
│   └── useWeather.test.ts
└── services/
    ├── weatherService.ts
    └── weatherService.test.ts
```

## Testing Components

### Example: Component Test

```typescript
import { render, screen } from '@testing-library/react';
import { WeatherCard } from './WeatherCard';

describe('WeatherCard', () => {
  it('displays weather data', () => {
    const weather = {
      temp: 20,
      description: 'Sunny',
      humidity: 65,
    };
    
    render(<WeatherCard weather={weather} />);
    
    expect(screen.getByText('20°C')).toBeInTheDocument();
    expect(screen.getByText('Sunny')).toBeInTheDocument();
  });

  it('handles loading state', () => {
    render(<WeatherCard isLoading />);
    expect(screen.getByText(/loading/i)).toBeInTheDocument();
  });

  it('handles error state', () => {
    render(<WeatherCard error="API Error" />);
    expect(screen.getByText(/error/i)).toBeInTheDocument();
  });
});
```

## Testing Hooks

### Example: Hook Test

```typescript
import { renderHook, waitFor } from '@testing-library/react';
import { useWeather } from './useWeather';

describe('useWeather', () => {
  it('fetches weather data', async () => {
    const { result } = renderHook(() => useWeather('London'));
    
    await waitFor(() => {
      expect(result.current.isLoading).toBe(false);
    });
    
    expect(result.current.data).toBeDefined();
    expect(result.current.data?.temp).toBeGreaterThan(-50);
  });
});
```

## Testing User Interactions

```typescript
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { CitySearch } from './CitySearch';

describe('CitySearch', () => {
  it('handles city search', async () => {
    const user = userEvent.setup();
    const onSearch = vi.fn();
    
    render(<CitySearch onSearch={onSearch} />);
    
    const input = screen.getByRole('textbox');
    await user.type(input, 'London');
    await user.click(screen.getByRole('button', { name: /search/i }));
    
    expect(onSearch).toHaveBeenCalledWith('London');
  });
});
```

## Mocking API Calls

```typescript
import { vi } from 'vitest';
import * as weatherService from '@/services/weatherService';

describe('Weather API', () => {
  it('mocks API response', async () => {
    const mockWeather = { temp: 20, description: 'Sunny' };
    
    vi.spyOn(weatherService, 'getCurrentWeather')
      .mockResolvedValue(mockWeather);
    
    const result = await weatherService.getCurrentWeather('London');
    expect(result).toEqual(mockWeather);
  });
});
```

## Coverage Goals

- **Overall**: >80%
- **Components**: >75%
- **Hooks**: >85%
- **Services**: >90%
- **Utils**: >95%

## View Coverage Report

```bash
npm run test:coverage
# Opens coverage/index.html
```

## Testing Best Practices

### Do's ✅
- Test user behavior, not implementation
- Use semantic queries (`getByRole`, `getByLabelText`)
- Test error states
- Test loading states
- Mock external dependencies
- Use meaningful test descriptions

### Don'ts ❌
- Don't test implementation details
- Don't use `getByTestId` unless necessary
- Don't test third-party libraries
- Don't write tests just for coverage
- Don't skip edge cases

## Continuous Integration

Tests run automatically on:
- Every push
- Every pull request
- Before deployment

See [CI/CD](CI-CD) for details.

---

**See also:**
- [Developer Guide](Developer-Guide)
- [API Reference](API-Reference)
- [CI/CD](CI-CD)
