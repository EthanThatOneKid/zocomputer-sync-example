---
format: zopack
version: "1.0"
name: zocomputer-sync-example
author: unknown.zo.computer
routes: 1
exported: 2026-06-18
---

# zocomputer-sync-example

## Routes

### `/api/hello-world` (api, public)

```typescript
import type { Context } from "hono";

export default (c: Context) => {
  return c.text("hello world");
};
```

