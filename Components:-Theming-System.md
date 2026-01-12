## Overview
The theming system in fog-ui centralizes visual design decisions using Material UI’s theming APIs.
It provides a shared theme context that ensures consistency across applications while allowing controlled customization.

Key responsibilities:
- Define default palette and typography
- Support theme overrides
- Enable runtime theme changes when required

The theming system is foundational and should be used as the root wrapper for applications consuming fog-ui.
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
```tsx
<FogThemeProvider
  overrides={{
    palette: {
      primary: { main: "#123456" }
    }
  }}
>

```
Overrides are merged using MUI’s theme utilities.

## Examples:

Theme exports
```tsx
import React from "react";
import { ThemeContextProvider, ThemeContext } from "fog-ui";
import { Button, Stack } from "@mui/material";

function ThemeControls() {
  const { toggleTheme, changePrimaryColor, mode, primaryColor } = React.useContext(ThemeContext);

  return (
    <Stack direction="row" spacing={2}>
      <Button variant="contained" onClick={toggleTheme}>
        Toggle theme (current: {mode})
      </Button>
      <Button variant="outlined" onClick={() => changePrimaryColor("#E91E63")}>
        Primary color (current: {primaryColor})
      </Button>
    </Stack>
  );
}

export default function App() {
  return (
    <ThemeContextProvider>
      <ThemeControls />
    </ThemeContextProvider>
  );
}
```

createFogTheme
```tsx
import React from "react";
import { createFogTheme } from "fog-ui";
import { ThemeProvider, CssBaseline, Button } from "@mui/material";

const theme = createFogTheme({
  palette: { primary: { main: "#123456" } },
});

export default function App() {
  return (
    <ThemeProvider theme={theme}>
      <CssBaseline />
      <Button variant="contained">Hello fog-ui</Button>
    </ThemeProvider>
  );
}

```