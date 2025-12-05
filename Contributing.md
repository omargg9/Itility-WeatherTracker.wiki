# Contributing

How to contribute to AI-WeatherTracker.

## Ways to Contribute

- 🐛 Report bugs
- 💡 Suggest features
- 📝 Improve documentation
- 🔧 Submit code changes
- ✅ Review pull requests
- 🌐 Add translations

## Getting Started

1. **Fork the repository**
2. **Clone your fork:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Itility-WeatherTracker.git
   ```
3. **Create a branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. **Make changes** following coding standards
5. **Test your changes:**
   ```bash
   npm test
   npm run lint
   npm run typecheck
   ```
6. **Commit:**
   ```bash
   git commit -m "feat: add your feature"
   ```
7. **Push:**
   ```bash
   git push origin feature/your-feature-name
   ```
8. **Open a Pull Request**

## Coding Standards

See [Developer Guide](Developer-Guide) for detailed standards.

### Quick Guidelines
- TypeScript strict mode
- No `any` types
- Functional React components
- Tailwind CSS for styling
- Write tests for new features
- Update documentation

## Commit Convention

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add weather alerts
fix: resolve map rendering issue
docs: update installation guide
style: format code
refactor: simplify API service
test: add component tests
chore: update dependencies
```

## Pull Request Process

1. **Title:** Clear, descriptive title
2. **Description:** Explain what and why
3. **Testing:** Describe how you tested
4. **Screenshots:** For UI changes
5. **Checklist:**
   - [ ] Code follows style guidelines
   - [ ] Tests pass
   - [ ] Documentation updated
   - [ ] No breaking changes (or documented)

## Reporting Bugs

Include:
- Clear description
- Steps to reproduce
- Expected vs actual behavior
- Environment (browser, OS)
- Screenshots if applicable

## Suggesting Features

Include:
- Use case / problem to solve
- Proposed solution
- Alternative solutions considered
- Mockups/examples if UI-related

## Code Review

All submissions require review. We'll:
- Review within 48 hours
- Provide constructive feedback
- Approve or request changes
- Merge when approved

## Adding Translations

1. Copy `src/i18n/locales/en.json`
2. Translate all strings
3. Update `src/i18n/config.ts`
4. Add language option to selector
5. Test all pages in new language

## Community Guidelines

- Be respectful and inclusive
- Welcome newcomers
- Give constructive feedback
- Focus on the code, not the person

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

---

**Questions?**
- [Open an issue](https://github.com/omargg9/Itility-WeatherTracker/issues)
- Check [Developer Guide](Developer-Guide)
- Read [FAQ](FAQ)
