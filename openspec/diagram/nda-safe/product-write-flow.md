# Product write flow (NDA-safe)

> Sanitized for external sharing: generic names only. Internal source: ../product-write-flow.md. Regenerate when the source changes.

```mermaid
sequenceDiagram
    participant C as MCP client
    participant S as MCP server
    participant A as Archive folder
    participant W as E-commerce platform API

    C->>S: update_product(sku, changes) [dry_run=true]
    S->>S: allow-list check (blocked / risky / unknown fields refused)
    S->>W: GET item (uncached)
    W-->>S: current item
    S-->>C: preview: diff of changed fields only
    C->>S: same call, dry_run=false (after user approval)
    S->>W: GET item (fresh)
    S->>A: write full snapshot (one file per write)
    S->>W: POST update endpoint {sku, changed fields}
    W-->>S: success message
    S->>W: GET item (fresh)
    S-->>C: verification per field + not_applied list + archive file
    Note over C,S: restore_product(archive) archives current state,<br/>refuses snapshots from other stores, sends differing writable fields, verifies
```
