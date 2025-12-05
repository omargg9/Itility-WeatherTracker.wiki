# Accessibility

Accessibility features and WCAG AA compliance.

## Accessibility Features

### Keyboard Navigation
- Full keyboard support
- Tab navigation
- Enter/Space activation
- Escape key closes modals
- Arrow key navigation in lists

### Screen Reader Support
- Semantic HTML
- ARIA labels
- ARIA live regions for updates
- Descriptive alt text
- Meaningful heading structure

### Visual Accessibility
- High contrast mode
- Scalable text (up to 200%)
- Focus indicators
- Color-blind friendly palette
- No color-only information

### Motion & Animations
- Reduced motion support
- Respects system preferences
- Optional animation toggle
- Smooth, predictable animations

## WCAG AA Compliance

### Perceivable
✅ Text alternatives for images
✅ Color contrast ratio >4.5:1
✅ Resizable text
✅ Distinguishable content

### Operable
✅ Keyboard accessible
✅ No keyboard traps
✅ Sufficient time for interactions
✅ No seizure-inducing content
✅ Clear navigation

### Understandable
✅ Readable text (language declared)
✅ Predictable navigation
✅ Input assistance and error messages
✅ Consistent identification

### Robust
✅ Valid HTML
✅ Compatible with assistive tech
✅ Proper ARIA usage

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Tab` | Navigate forward |
| `Shift + Tab` | Navigate backward |
| `Enter` / `Space` | Activate button/link |
| `Esc` | Close modal/dropdown |
| `Arrow Keys` | Navigate lists |
| `Ctrl/Cmd + K` | Open search |
| `Ctrl/Cmd + D` | Toggle dark mode |

## Screen Reader Testing

Tested with:
- NVDA (Windows)
- JAWS (Windows)
- VoiceOver (macOS/iOS)
- TalkBack (Android)

## ARIA Landmarks

```html
<header role="banner">
<nav role="navigation">
<main role="main">
<aside role="complementary">
<footer role="contentinfo">
```

## Focus Management

- Visible focus indicators
- Logical tab order
- Focus trap in modals
- Focus restoration
- Skip to main content link

## Color Contrast

### Light Mode
- Background: #FFFFFF
- Text: #1F2937
- Contrast: 16:1

### Dark Mode
- Background: #111827
- Text: #F9FAFB
- Contrast: 15:1

### Interactive Elements
- Normal: 4.5:1 minimum
- Large text: 3:1 minimum
- Focus indicators: 3:1

## Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Testing

### Automated Testing
```bash
npm run test:a11y
```

### Manual Testing
- Keyboard-only navigation
- Screen reader walkthrough
- Color blindness simulator
- Zoom to 200%

### Tools Used
- axe DevTools
- WAVE
- Lighthouse Accessibility
- React Testing Library

## Best Practices

### Do's ✅
- Use semantic HTML
- Provide alt text
- Ensure keyboard access
- Test with screen readers
- Maintain focus order
- Use ARIA appropriately

### Don'ts ❌
- Don't rely on color alone
- Don't create keyboard traps
- Don't use low contrast
- Don't auto-play media
- Don't skip heading levels
- Don't override zoom

## Reporting Issues

Found an accessibility issue?
[Report it](https://github.com/omargg9/Itility-WeatherTracker/issues) with:
- Description
- Assistive tech used
- Steps to reproduce
- Expected behavior

---

**See also:**
- [Feature Overview](Feature-Overview)
- [Developer Guide](Developer-Guide)
- [Testing Guide](Testing-Guide)
