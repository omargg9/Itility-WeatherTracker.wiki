# Installation Guide

This guide will help you set up AI-WeatherTracker on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** 18.0 or higher ([Download](https://nodejs.org/))
- **npm** 9.0+ or **yarn** 1.22+ (comes with Node.js)
- **Git** ([Download](https://git-scm.com/))
- **OpenWeatherMap API Key** ([Get free key](https://openweathermap.org/api))

### Verify Prerequisites

```bash
node --version   # Should be 18.0+
npm --version    # Should be 9.0+
git --version    # Any recent version
```

---

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/omargg9/Itility-WeatherTracker.git
cd Itility-WeatherTracker
```

### 2. Install Dependencies

```bash
npm install
```

This will install all required packages including:
- React 19.2
- TypeScript 5.3
- Vite 6.0
- Tailwind CSS 4
- TanStack Query 5
- And more...

### 3. Set Up Environment Variables

Create a `.env` file in the root directory:

```bash
cp .env.example .env
```

Edit `.env` and add your OpenWeatherMap API key:

```env
VITE_OPENWEATHER_API_KEY=your_api_key_here
```

**Getting an API Key:**
1. Visit [OpenWeatherMap](https://openweathermap.org/api)
2. Sign up for a free account
3. Navigate to API Keys section
4. Copy your API key
5. Paste it in the `.env` file

### 4. Start Development Server

```bash
npm run dev
```

The application will start at: `http://localhost:5173`

---

## Verify Installation

Once the dev server is running:

1. Open `http://localhost:5173` in your browser
2. You should see the weather app interface
3. Try searching for a city (e.g., "London")
4. Weather data should load successfully

---

## Common Issues

### Port Already in Use

If port 5173 is occupied:

```bash
# Vite will automatically try the next available port
# Or specify a custom port:
npm run dev -- --port 3000
```

### API Key Not Working

- Ensure your API key is valid
- New keys may take a few minutes to activate
- Check for typos in the `.env` file
- Restart the dev server after changing `.env`

### Module Not Found Errors

```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### TypeScript Errors

```bash
# Run type checking
npm run typecheck
```

---

## Next Steps

- **[Quick Start Guide](Quick-Start)** - Learn basic features
- **[Configuration](Configuration)** - Advanced configuration options
- **[Developer Guide](Developer-Guide)** - Start contributing

---

## Development Scripts

```bash
npm run dev          # Start dev server
npm run build        # Build for production
npm run preview      # Preview production build
npm run test         # Run tests
npm run test:ui      # Run tests with UI
npm run test:coverage # Generate coverage report
npm run lint         # Run ESLint
npm run typecheck    # Run TypeScript checks
```

---

*Need help? Check the [Troubleshooting](Troubleshooting) guide or [open an issue](https://github.com/omargg9/Itility-WeatherTracker/issues).*
