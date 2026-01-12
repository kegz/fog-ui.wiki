
## Tabs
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

