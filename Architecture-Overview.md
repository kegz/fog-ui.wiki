# Architecture Overview

fog-ui is structured as a modular UI library with clear separation of concerns.

## High-level structure

- `components/` – UI components (cards, forms, tables, charts, etc.)
- `context/` – Shared React contexts (theme, configuration)
- `theme/` – MUI theme creation and defaults
- `hooks/` – Reusable hooks
- `style/` – Shared MUI style objects
- `test/` – Shared test utilities

## Design rules

- Components compose MUI primitives rather than reimplementing them
- Business logic lives outside components when possible
- Theme decisions are centralized
- No global CSS
