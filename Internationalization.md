# Internationalization (i18n)

Multi-language support in AI-WeatherTracker.

## Supported Languages

- 🇬🇧 English (en)
- 🇪🇸 Spanish (es)
- 🇫🇷 French (fr)
- 🇩🇪 German (de)

## Features

### Auto-Detection
- Detects browser language
- Falls back to English
- User can override

### Language Switching
- Instant language change
- No page reload required
- Preference persisted
- Affects all UI text

### Coverage
- UI labels and buttons
- Error messages
- Weather descriptions
- Help text
- Accessibility labels

## Using i18n

### In Components

```typescript
import { useTranslation } from 'react-i18next';

function Component() {
  const { t } = useTranslation();
  
  return (
    <div>
      <h1>{t('welcome.title')}</h1>
      <p>{t('welcome.description')}</p>
    </div>
  );
}
```

### With Variables

```typescript
t('weather.temperature', { temp: 20 })
// English: "Temperature: 20°C"
// Spanish: "Temperatura: 20°C"
```

### Pluralization

```typescript
t('favorites.count', { count: 5 })
// count = 0: "No favorites"
// count = 1: "1 favorite"
// count > 1: "5 favorites"
```

## Translation Files

Located in `src/i18n/locales/`

### Structure

```json
{
  "common": {
    "search": "Search",
    "favorites": "Favorites",
    "settings": "Settings"
  },
  "weather": {
    "temperature": "Temperature",
    "humidity": "Humidity",
    "wind": "Wind"
  },
  "errors": {
    "notFound": "City not found",
    "network": "Network error"
  }
}
```

## Adding a Language

1. **Create translation file:**
   ```
   src/i18n/locales/nl.json
   ```

2. **Add translations:**
   ```json
   {
     "common": {
       "search": "Zoeken",
       "favorites": "Favorieten"
     }
   }
   ```

3. **Register language:**
   ```typescript
   // src/i18n/config.ts
   import nl from './locales/nl.json';
   
   i18n.addResourceBundle('nl', 'translation', nl);
   ```

4. **Add to language selector:**
   ```typescript
   const languages = [
     { code: 'en', name: 'English' },
     { code: 'es', name: 'Español' },
     { code: 'fr', name: 'Français' },
     { code: 'de', name: 'Deutsch' },
     { code: 'nl', name: 'Nederlands' },
   ];
   ```

## Configuration

```typescript
// src/i18n/config.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import LanguageDetector from 'i18next-browser-languagedetector';

i18n
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    fallbackLng: 'en',
    supportedLngs: ['en', 'es', 'fr', 'de'],
    interpolation: {
      escapeValue: false,
    },
  });
```

## Best Practices

### Do's ✅
- Use descriptive keys
- Organize by feature/page
- Include context in keys
- Test all languages
- Keep translations short
- Use proper punctuation

### Don'ts ❌
- Don't hardcode strings
- Don't split sentences
- Don't rely on word order
- Don't forget plurals
- Don't use abbreviations
- Don't mix languages

## Testing

```typescript
import { render } from '@testing-library/react';
import { I18nextProvider } from 'react-i18next';
import i18n from './i18n/config';

test('renders in Spanish', () => {
  i18n.changeLanguage('es');
  render(
    <I18nextProvider i18n={i18n}>
      <Component />
    </I18nextProvider>
  );
});
```

## RTL Support

Ready for RTL languages:

```css
[dir="rtl"] {
  direction: rtl;
  text-align: right;
}
```

## Contributing Translations

See [Contributing](Contributing) for guidelines on:
- Translation quality
- Cultural considerations
- Testing requirements
- Review process

---

**See also:**
- [Contributing](Contributing)
- [Developer Guide](Developer-Guide)
- [Accessibility](Accessibility)
