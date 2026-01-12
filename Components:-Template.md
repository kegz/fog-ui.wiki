## Overview
Template components define high-level layout and page structure patterns.
They are intended to provide consistent scaffolding for application pages without enforcing business logic.

These components typically include:
- Navigation containers
- Page headers and wrappers
- Layout composition utilities

Templates help standardize page structure while allowing application-specific content to remain flexible.
## Examples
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
