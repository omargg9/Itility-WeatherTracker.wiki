# CI/CD

Continuous Integration and Deployment setup.

## GitHub Actions

Located in `.github/workflows/`

### Main Workflow

```yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test
      - run: npm run build

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run build
      - uses: vercel/vercel-action@v1
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
```

## Automated Checks

### On Every Push
- Linting (ESLint)
- Type checking (TypeScript)
- Unit tests (Vitest)
- Build verification

### On Pull Requests
- All above checks
- Code coverage report
- Bundle size analysis
- Preview deployment

## Branch Protection

Recommended settings:
- Require status checks to pass
- Require review before merging
- Require linear history
- Include administrators

## Secrets

Add to GitHub repository secrets:
- `VERCEL_TOKEN`
- `VITE_OPENWEATHER_API_KEY`

## Deploy Previews

Automatic preview deployments for PRs:
- Each PR gets a unique URL
- Test changes before merging
- Share with team/stakeholders

## Status Badges

Add to README:

```markdown
![CI](https://github.com/omargg9/Itility-WeatherTracker/workflows/CI/badge.svg)
![Deploy](https://github.com/omargg9/Itility-WeatherTracker/workflows/Deploy/badge.svg)
```

## Deployment Triggers

- **Main branch:** Auto-deploy to production
- **Pull requests:** Deploy preview
- **Tags:** Deploy specific version

## Rollback Process

If deployment fails:
1. Check GitHub Actions logs
2. Fix the issue
3. Push fix or revert commit
4. Auto-deploy triggers again

## Monitoring

Track deployments:
- GitHub Actions dashboard
- Vercel/Netlify dashboard
- Email notifications
- Slack integration (optional)

---

**See also:**
- [Deployment Guide](Deployment-Guide)
- [Testing Guide](Testing-Guide)
- [Developer Guide](Developer-Guide)
