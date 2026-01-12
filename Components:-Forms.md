## Overview
Form components in fog-ui provide flexible, schema-driven form generation built on MUI primitives.
They are intended to reduce repetitive form wiring while remaining explicit and predictable.

Key goals include:
- Declarative field configuration
- Consistent validation behavior
- Clear separation of form state and submission logic

Form components support common patterns such as search forms, modal forms, and dynamic field sets, while allowing consumers to control submission and side effects.
## Examples
- Form (exported as Form but implemented as GenericForm)
```tsx
import React from "react";
import { Form } from "fog-ui";

export default function ExampleForm() {
  const fields = [
    { name: "email", label: "Email", type: "email", required: true, width: "full" },
    { name: "role", label: "Role", type: "select", width: "half", options: [
      { label: "Admin", value: "admin" },
      { label: "User", value: "user" },
    ]},
    { name: "enabled", label: "Enabled", type: "switch", width: "half", defaultValue: true },
    { name: "rating", label: "Rating", type: "rating", width: "full", defaultValue: 3 },
  ];

  return (
    <Form
      fields={fields}
      submitButtonText="Save"
      cancelButtonText="Cancel"
      onCancel={() => console.log("Cancelled")}
      onSubmit={(formData) => {
        console.log("Submitted:", formData);
      }}
    />
  );
}

```
- SearchForm
```tsx
import React from "react";
import { SearchForm } from "fog-ui";

export default function ExampleSearchForm() {
  const data = [
    { name: "query", label: "Query", type: "text", width: "full" },
    { name: "status", label: "Status", type: "select", width: "half", options: [
      { label: "Any", value: "" },
      { label: "Open", value: "open" },
      { label: "Closed", value: "closed" },
    ]},
  ];

  return (
    <SearchForm
      title="Search"
      data={data}
      handleFormSubmit={(values) => console.log("Search values:", values)}
    />
  );
}

```
- PopUpForm
```tsx
import React from "react";
import { PopUpForm } from "fog-ui";

export default function ExamplePopUpForm() {
  const suitesFormFields = [
    { name: "name", label: "Suite name", type: "text", required: true, width: "full" },
    { name: "description", label: "Description", type: "textarea", width: "full" },
  ];

  return (
    <PopUpForm
      title="Create New Suite"
      buttonText="Create Suite"
      submitText="Create"
      suitesFormFields={suitesFormFields}
      onSubmit={async (formData) => {
        console.log("Create suite:", formData);
      }}
    />
  );
}

```
