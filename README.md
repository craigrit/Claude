# Claude

This repository follows a standard branching strategy:

| Branch | Purpose |
|--------|---------|
| `main` | Source of truth, mirrors production |
| `prod`  | Live environment — what real users see |
| `uat`   | Testing/sign-off before going live |
| `dev`   | Active development |

## Flow

```
dev  →  uat  →  prod  →  main
```

Changes are always promoted forward, never developed directly on `prod` or `main`.
