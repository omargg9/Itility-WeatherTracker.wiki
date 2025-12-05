# Deployment Guide

Deploy AI-WeatherTracker to production.

## Deployment Options

### Vercel (Recommended)

1. **Install Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **Deploy:**
   ```bash
   vercel
   ```

3. **Add environment variables** in Vercel dashboard:
   - `VITE_OPENWEATHER_API_KEY`

4. **Auto-deploy:** Push to main branch

### Netlify

1. **Install Netlify CLI:**
   ```bash
   npm i -g netlify-cli
   ```

2. **Build:**
   ```bash
   npm run build
   ```

3. **Deploy:**
   ```bash
   netlify deploy --prod --dir=dist
   ```

4. **Environment variables:** Set in Netlify dashboard

### GitHub Pages

1. **Install gh-pages:**
   ```bash
   npm i -D gh-pages
   ```

2. **Add to package.json:**
   ```json
   {
     "scripts": {
       "deploy": "gh-pages -d dist"
     }
   }
   ```

3. **Build and deploy:**
   ```bash
   npm run build
   npm run deploy
   ```

### Docker

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY . .
RUN npm run build
EXPOSE 5173
CMD ["npm", "run", "preview"]
```

**Build and run:**
```bash
docker build -t weather-tracker .
docker run -p 5173:5173 weather-tracker
```

## Pre-Deployment Checklist

- [ ] All tests passing
- [ ] No console errors
- [ ] Environment variables set
- [ ] Build succeeds locally
- [ ] API keys configured
- [ ] Error tracking setup (optional)
- [ ] Analytics configured (optional)

## Environment Variables

Production `.env`:
```env
VITE_OPENWEATHER_API_KEY=your_production_key
```

## Build Command

```bash
npm run build
```

**Output:** `dist/` directory

## Preview Build Locally

```bash
npm run preview
```

Visit: `http://localhost:4173`

## Performance Optimization

- Enable gzip compression
- Use CDN for static assets
- Configure caching headers
- Enable HTTP/2
- Minimize bundle size

## Monitoring

Consider adding:
- Error tracking (Sentry)
- Analytics (Google Analytics)
- Performance monitoring
- Uptime monitoring

## Custom Domain

### Vercel
1. Go to Project Settings → Domains
2. Add your domain
3. Configure DNS

### Netlify
1. Go to Domain Settings
2. Add custom domain
3. Configure DNS records

## SSL/HTTPS

All platforms provide free SSL:
- Vercel: Automatic
- Netlify: Automatic
- GitHub Pages: Automatic for `.github.io`

## Rollback

### Vercel
```bash
vercel rollback
```

### Netlify
Use dashboard to restore previous deploy

---

**See also:**
- [CI/CD](CI-CD) - Automated deployment
- [Configuration](Configuration)
- [Architecture](Architecture)
