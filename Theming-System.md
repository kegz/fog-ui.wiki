# Theming

fog-ui provides a centralized theming system built on MUI.

## FogThemeProvider

`FogThemeProvider` wraps MUI’s ThemeProvider and applies:
- Default palette
- Typography
- Component overrides
- CssBaseline

```tsx
<FogThemeProvider>
  <App />
</FogThemeProvider>
```

## Theme overrides

You can pass partial overrides:
```tsx<FogThemeProvider
  overrides={{
    palette: {
      primary: { main: "#123456" }
    }
  }}
>

```
Overrides are merged using MUI’s theme utilities.
---

