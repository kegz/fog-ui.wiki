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

## 5. Components

**Page name:** `Components`

High-level index only (details per category).

```md
# Components

fog-ui components are grouped by function.

## Cards
- PermissionCard
- UserGroupCard
- CardListContainer
- MetricCardGrid

## Forms
- Form
- SearchForm
- PopUpForm
- Validation utilities

## Tables
- DataTable
- NestedTable
- DataRow
- NoDataTableRow

## Charts
- TrendAnalyticsChart
- GenericPieChart

## Lists
- AccordionList
- CircularProgressList



