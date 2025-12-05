# Developer Guide

Complete guide for contributing to AI-WeatherTracker.

## Quick Start

```bash
git clone https://github.com/omargg9/Itility-WeatherTracker.git
cd Itility-WeatherTracker
npm install
cp .env.example .env
# Add your API key to .env
npm run dev
```

## Project Structure

```
src/
├── components/     # React components
├── hooks/          # Custom React hooks
├── services/       # API service layer
├── context/        # React Context providers
├── lib/            # Utilities and helpers
├── types/          # TypeScript type definitions
├── i18n/           # Translation files
└── pages/          # Route components
```

## Development Workflow

1. **Branch**: `git checkout -b feature/your-feature`
2. **Code**: Follow coding standards below
3. **Test**: `npm test`
4. **Lint**: `npm run lint`
5. **Type Check**: `npm run typecheck`
6. **Commit**: Use conventional commits
7. **Push**: `git push origin feature/your-feature`
8. **PR**: Open pull request

## Coding Standards

### TypeScript
- Use strict mode
- No `any` types
- Define interfaces for all props
- Use type inference where possible

### React Components
- Functional components only
- TypeScript for all components
- Props interface above component
- Use custom hooks for logic
- Keep components small and focused

### Styling
- Tailwind CSS utilities
- Mobile-first responsive design
- Dark mode support via `dark:` prefix
- Use theme-aware colors

### File Naming
- Components: PascalCase (e.g., `WeatherCard.tsx`)
- Hooks: camelCase with `use` prefix (e.g., `useWeather.ts`)
- Utils: camelCase (e.g., `formatDate.ts`)
- Types: PascalCase (e.g., `WeatherData.ts`)

## Testing

```bash
npm test              # Run all tests
npm run test:ui       # Visual test interface
npm run test:coverage # Generate coverage report
npm run test:watch    # Watch mode
```

### Testing Guidelines
- Test user interactions
- Test error states
- Test edge cases
- Aim for >80% coverage

## Available Scripts

```bash
npm run dev          # Dev server (localhost:5173)
npm run build        # Production build
npm run preview      # Preview production build
npm run lint         # Lint code
npm run typecheck    # TypeScript check
npm run ci           # Run all checks (lint + typecheck + test)
```

## Commit Guidelines

Use conventional commits:
```
feat: add weather maps
fix: resolve search autocomplete bug
docs: update README
style: format code
refactor: simplify API service
test: add weather service tests
chore: update dependencies
```

## Tech Stack

- **React 19.2** - UI framework
- **TypeScript 5.3** - Type safety
- **Vite 6.0** - Build tool
- **Tailwind CSS 4** - Styling
- **TanStack Query 5** - Server state
- **Framer Motion 12** - Animations
- **Vitest** - Testing
- **i18next** - Internationalization

---

**See also:**
- [Architecture](Architecture)
- [Testing Guide](Testing-Guide)
- [Contributing](Contributing)
- [API Reference](API-Reference)
