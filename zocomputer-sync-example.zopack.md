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

### `/hello-world` (page, public)

```typescript
export default function HelloWorldPage() {
  return (
    <main className="min-h-screen bg-background text-foreground flex items-center justify-center p-6">
      <h1 className="text-4xl font-semibold tracking-tight">hello world</h1>
    </main>
  );
}
```
