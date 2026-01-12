## Overview
Cards in fog-ui provide structured, reusable containers for presenting grouped information and actions.
They are designed to standardize common application patterns such as permission management, summary views, metric overviews, and filter-driven content blocks.

These components focus on:
- Clear visual hierarchy
- Consistent spacing and actions
- Explicit user interactions (view, edit, toggle)

Cards are composable and data-driven, allowing applications to render complex UI states while keeping business logic outside the component layer.

Use cards when you need:
- Reusable summary blocks
- Action-oriented UI elements
- Consistent presentation of grouped data
## Examples
- CardView
```tsx
import React from "react";
import { CardView } from "fog-ui";
import { Typography } from "@mui/material";

export default function ExampleCardView() {
  return (
    <CardView
      title="User Permissions"
      description="Manage permission switches for a user."
      component={<Typography variant="body2">Custom content area</Typography>}
      onViewClick={() => console.log("View clicked")}
    />
  );
}

```
- CardListContainer
```tsx
import React from "react";
import { CardListContainer } from "fog-ui";

export default function ExampleCardListContainer() {
  return (
    <CardListContainer
      cards={[
        { id: 1, title: "Card 1", description: "First card", onViewClick: () => console.log("1") },
        { id: 2, title: "Card 2", description: "Second card", onViewClick: () => console.log("2") },
      ]}
    />
  );
}

```
- FilterFormCard
```tsx
import React from "react";
import { FilterFormCard } from "fog-ui";

export default function ExampleFilterFormCard() {
  const filterFormFields = [
    { name: "name", label: "Name contains", type: "text", width: "full" },
    { name: "active", label: "Active", type: "switch", width: "half" },
  ];

  return (
    <FilterFormCard
      name="user_filter"
      filterFormFields={filterFormFields}
      onChange={(values) => console.log("Filter values:", values)}
    />
  );
}

```
- PermissionCard
```tsx
import React from "react";
import { PermissionCard } from "fog-ui";

export default function ExamplePermissionCard() {
  return (
    <PermissionCard
      data={{
        _id: "perm1",
        name: "booking_management",
        actions: ["create", "read", "update", "delete"],
        __v: 0,
      }}
    />
  );
}

```
- UserGroupCard
```tsx
import React from "react";
import { UserGroupCard } from "fog-ui";

export default function ExampleUserGroupCard() {
  return (
    <UserGroupCard
      _id="group1"
      name="qa_team"
      description="Quality Engineering group"
      permissionsList={["test_read", "test_write", "run_execute"]}
      allowDelete={true}
      allowUpdate={true}
    />
  );
}

```

- MetricCardGrid
```tsx
import React from "react";
import { MetricCardGrid } from "fog-ui";
import BugReportIcon from "@mui/icons-material/BugReport";
import SpeedIcon from "@mui/icons-material/Speed";

export default function ExampleMetricCardGrid() {
  return (
    <MetricCardGrid
      data={[
        {
          icon: <BugReportIcon />,
          title: "Defects",
          value: 42,
          isPercentage: false,
          color: "red",
          trend: { original: 35, current: 42, desiredOutcome: "decline" },
        },
        {
          icon: <SpeedIcon />,
          title: "Automation",
          value: 78.2,
          isPercentage: true,
          color: "green",
          trend: { original: 70, current: 78.2, desiredOutcome: "incline" },
        },
      ]}
    />
  );
}

```