- List (exported as List but implemented as GenericList)
```tsx
import React from "react";
import { BrowserRouter } from "react-router-dom";
import { List } from "fog-ui";
import HomeIcon from "@mui/icons-material/Home";

export default function ExampleList() {
  return (
    <BrowserRouter>
      <List
        items={[
          { id: 1, title: "Home", icon: <HomeIcon />, link: "/home" },
          { id: 2, title: "Non-clickable item" },
        ]}
      />
    </BrowserRouter>
  );
}

```
- AccordionList
```tsx
import React from "react";
import { AccordionList } from "fog-ui";
import { Typography } from "@mui/material";

export default function ExampleAccordionList() {
  return (
    <AccordionList
      items={[
        { id: 1, title: "Quality", percentage

```
- CircularProgressList
```tsx
import React from "react";
import { CircularProgressList } from "fog-ui";

export default function ExampleCircularProgressList() {
  return (
    <CircularProgressList
      items={[
        { id: 1, value: 78, title: "Automation" },
        { id: 2, value: 92, title: "Coverage" },
      ]}
    />
  );
}

```

