## Overview
Table components in fog-ui provide structured, data-driven representations of tabular data with optional nesting and interaction.
They support complex data sets while maintaining readability and performance.

Primary features include:
- Configurable columns
- Nested and expandable rows
- Loading and empty states

Tables are designed for data-heavy views where consistency, accessibility, and predictable behavior are critical.
## Examples
- DataTable
```tsx
import React from "react";
import { DataTable } from "fog-ui";

type User = { _id: string; name: string; role: string; email: string };

const data: User[] = [
  { _id: "u1", name: "Alice", role: "Admin", email: "alice@test.com" },
  { _id: "u2", name: "Bob", role: "User", email: "bob@test.com" },
];

const columns = [
  { key: "name", label: "Name" },
  { key: "role", label: "Role" },
  { key: "email", label: "Email" },
];

export default function ExampleDataTable() {
  return (
    <DataTable<User>
      title="Users"
      data={data}
      columns={columns}
      loading={false}
      emptyMessage="No users found."
      onRowExpand={(item) => {
        // Fired once per expanded row (your component guards repeat firing)
        console.log("Expanded:", item);
      }}
    />
  );
}
```
- NestedTable (DataTable with nested rows)
```tsx
import React from "react";
import { DataTable } from "fog-ui";

type Project = { _id: string; name: string; releases: { _id: string; version: string }[] };

const projects: Project[] = [
  { _id: "p1", name: "Core Platform", releases: [{ _id: "r1", version: "1.0.0" }] },
  { _id: "p2", name: "Mobile App", releases: [{ _id: "r2", version: "2.3.1" }, { _id: "r3", version: "2.4.0" }] },
];

export default function ExampleNestedDataTable() {
  return (
    <DataTable<Project>
      title="Projects"
      data={projects}
      columns={[{ key: "name", label: "Project" }]}
      nestedConfig={{
        getNestedData: (item) => item.releases,
        nestedColumns: [{ key: "version", label: "Release Version" }],
        loading: false,
      }}
    />
  );
}
```
- NestedTable
```tsx
import React from "react";
import { NestedTable } from "fog-ui";

type Parent = { releases: { _id: string; version: string }[] };

export default function ExampleNestedTable() {
  const item: Parent = { releases: [{ _id: "r1", version: "1.0.0" }] };

  return (
    <NestedTable
      columns={[{ key: "version", label: "Version" }]}
      isOpen={true}
      item={item}
      nestedConfig={{
        getNestedData: (parent) => parent.releases,
        nestedColumns: [{ key: "version", label: "Release Version" }],
        loading: false,
      }}
    />
  );
}

```

- DataRow (exported; usually used by DataTable)
```tsx
import React from "react";
import { DataRow } from "fog-ui";

type Row = { name: string; status: string };

export default function ExampleDataRow() {
  const item: Row = { name: "Build 12", status: "Passed" };

  return (
    <table>
      <tbody>
        <DataRow<Row>
          item={item}
          id="row1"
          isOpen={false}
          onToggle={() => {}}
          columns={[
            { key: "name", label: "Name" },
            { key: "status", label: "Status" },
          ]}
        />
      </tbody>
    </table>
  );
}

```
- TableHeader
```tsx
import React from "react";
import { TableHeader } from "fog-ui";
import { Table } from "@mui/material";

export default function ExampleTableHeader() {
  return (
    <Table size="small">
      <TableHeader
        columns={[
          { key: "name", label: "Name" },
          { key: "status", label: "Status", align: "center" },
        ]}
        hasNested={true}
        hasActions={true}
      />
    </Table>
  );
}

```
- DataLoading
```tsx
import React from "react";
import { DataLoading } from "fog-ui";
import { Table, TableBody } from "@mui/material";

export default function ExampleDataLoading() {
  const columns = [{ key: "name", label: "Name" }];

  return (
    <Table>
      <TableBody>
        <DataLoading columns={columns} />
      </TableBody>
    </Table>
  );
}
```
- NoDataTableRow
```tsx
import React from "react";
import { NoDataTableRow } from "fog-ui";
import { Table, TableBody } from "@mui/material";

export default function ExampleNoData() {
  const columns = [{ key: "name", label: "Name" }];

  return (
    <Table>
      <TableBody>
        <NoDataTableRow columns={columns} message="Nothing to show yet." />
      </TableBody>
    </Table>
  );
}

```

