## Overview
Tab components provide a simple way to segment related content within a single view.
They are intended to organize content without introducing routing complexity.

Tabs emphasize:
- Clear content separation
- Minimal configuration
- Predictable rendering behavior

They are best used when users need to switch between related datasets or views within the same context.
## Examples
Tabs (exported as Tabs but implemented as GenericTabs)
```tsx
import React from "react";
import { Tabs } from "fog-ui";
import { Box } from "@mui/material";

export default function ExampleTabs() {
  return (
    <Box sx={{ p: 2 }}>
      <Tabs
        tabsData={[
          { label: "Overview", content: <div>Overview content</div> },
          { label: "Details", content: <div>Details content</div> },
        ]}
      />
    </Box>
  );
}
```

