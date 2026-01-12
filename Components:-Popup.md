```tsx
import React from "react";
import { Popup } from "fog-ui";
import { Button, Typography } from "@mui/material";

export default function ExamplePopup() {
  const [open, setOpen] = React.useState(false);

  return (
    <>
      <Button variant="contained" onClick={() => setOpen(true)}>
        Open popup
      </Button>

      <Popup
        title="Confirm action"
        open={open}
        onClose={() => setOpen(false)}
        component={<Typography>Are you sure you want to continue?</Typography>}
        buttons={[
          { text: "Cancel", onClick: () => setOpen(false) },
          { text: "Confirm", onClick: () => { console.log("Confirmed"); setOpen(false); } },
        ]}
      />
    </>
  );
}

```


