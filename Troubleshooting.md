# Troubleshooting

## Common Issues

### API Key Not Working
1. Check `.env` file
2. Verify no typos
3. Restart dev server
4. New keys take a few minutes to activate

### Data Not Loading  
1. Check internet connection
2. Verify API key
3. Check rate limit (60 calls/min)
4. Check browser console

### Installation Errors
```bash
rm -rf node_modules package-lock.json
npm install
```

### Search Not Finding Location
- Use full city name
- Include country code (e.g., "London, GB")
- Try alternate spellings

### Maps Not Displaying
1. Check browser console
2. Hard refresh (Cmd/Ctrl + Shift + R)
3. Check network allows tile servers

### Performance Issues
1. Reduce favorites count
2. Clear browser cache
3. Enable "Reduce Motion"
4. Update browser

## Need More Help?

[Open an issue](https://github.com/omargg9/Itility-WeatherTracker/issues) with:
- Problem description
- Steps to reproduce
- Browser/OS info
- Screenshots

---

See: [FAQ](FAQ) | [Installation Guide](Installation-Guide)
