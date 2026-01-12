- TrendAnalyticsChart
```tsx
import React from "react";
import { TrendAnalyticsChart } from "fog-ui";

export default function ExampleTrendChart() {
  return (
    <TrendAnalyticsChart
      chartData={{
        title: "Weekly Runs",
        xAxisKey: "week",
        data: [
          { week: "W1", passed: 120, failed: 12 },
          { week: "W2", passed: 140, failed: 8 },
          { week: "W3", passed: 155, failed: 15 },
        ],
        series: [
          { name: "Passed", dataKey: "passed", color: "#4CAF50" },
          { name: "Failed", dataKey: "failed", color: "#F44336" },
        ],
        metrics: [
          { label: "Total", value: "450" },
          { label: "Failure rate", value: "7.8%" },
        ],
      }}
    />
  );
}

```
- GenericPieChart
```tsx
import React from "react";
import { GenericPieChart } from "fog-ui";

export default function ExamplePieChart() {
  return (
    <GenericPieChart
      title="Run Status"
      data={[
        { status: "Passed", count: 80, percentage: 80, color: "#4CAF50" },
        { status: "Failed", count: 15, percentage: 15, color: "#F44336" },
        { status: "Skipped", count: 5, percentage: 5, color: "#9E9E9E" },
      ]}
      onRefresh={() => console.log("Refresh")}
      onExportCsv={() => console.log("Export CSV")}
    />
  );
}

```

