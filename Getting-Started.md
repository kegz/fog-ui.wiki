# Getting Started

## Installation

```bash
npm install fog-ui
```

fog-ui relies on Material UI and Emotion. Ensure these are installed:

```bash
npm install @mui/material @mui/system @emotion/react @emotion/styled
```

## Basic Usage
```typescriptimport { FogThemeProvider } from "fog-ui";
import { PermissionCard } from "fog-ui";

function App() {
  return (
    <FogThemeProvider>
      <PermissionCard />
    </FogThemeProvider>
  );
}
```