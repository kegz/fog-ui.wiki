- PageWrapper
```tsx
import React from "react";
import { BrowserRouter } from "react-router-dom";
import { PageWrapper } from "fog-ui";

const menuItems = {
  Main: [
    { label: "Dashboard", path: "/dashboard" },
    { label: "Projects", path: "/projects" },
  ],
  Admin: [{ label: "Configuration", path: "/configuration" }],
};

export default function AppShell() {
  return (
    <BrowserRouter>
      <PageWrapper menuItems={menuItems}>
        <div style={{ padding: 16 }}>Your page content here</div>
      </PageWrapper>
    </BrowserRouter>
  );
}

```
- Topbar
```tsx
import React from "react";
import { BrowserRouter } from "react-router-dom";
import { Topbar } from "fog-ui";

export default function ExampleTopbar() {
  return (
    <BrowserRouter>
      <Topbar pageTitle="My Page Title" />
    </BrowserRouter>
  );
}

```
