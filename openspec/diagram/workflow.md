# WebJaguar MCP - User Workflow

How a person installs and configures the extension in VS Code, and how an MCP client uses its tools, including the read and write (preview, approve, apply) paths.

## Install and configure

```mermaid
flowchart TD
    A["Install the extension (VSIX)"] --> B["Command: WebJaguar MCP - Add or Edit Profile"]
    B --> C["Enter profile name and store URL<br/>optional environment label and extra writable fields"]
    C --> D["Settings saved: webjaguarMcp.profiles<br/>user level only, no credentials"]
    B --> E["Password-style input boxes:<br/>API username, then API password"]
    E --> F[("VS Code Secret Storage<br/>plus fingerprint of the profile settings")]
    D --> G{"Profile has a name and a store URL?"}
    G -->|No| H["Server not offered to the MCP client"]
    G -->|Yes| I["Server listed as WebJaguar (profile name)"]
    I --> J{"Stored credentials present and fingerprint matches?"}
    J -->|No| K["Prompt for username and password again"]
    K --> F
    F --> J
    J -->|Yes| L["Start dist/server.js with WEBJAGUAR_* env"]
    L --> M{"loadConfig() valid?<br/>store URL, API path, field names, numbers"}
    M -->|No| N["Fatal error on stderr, process exits 1"]
    M -->|Yes| O["Tools offered to the MCP client"]
    O --> P{"WEBJAGUAR_ALLOW_WRITES set to true?"}
    P -->|No| Q["Read-only tool set"]
    P -->|Yes| R["Read tools plus update and restore product tools"]
    B -.->|"Clear Stored Credentials command"| F
```

## Using the tools

```mermaid
sequenceDiagram
    actor U as User
    participant C as MCP client (chat agent)
    participant S as webjaguar-mcp server
    participant W as WebJaguar REST API
    participant A as Local archive folder

    U->>C: Ask for product, order or customer information (read)
    C->>S: tools/call webjaguar_search_products
    S->>W: GET productSearch (Basic auth)
    W-->>S: JSON
    S-->>C: capped, redacted result
    C-->>U: Answer

    U->>C: Change product fields (write request)
    C->>S: webjaguar_update_product(sku, changes) with dry_run default true
    S->>S: checkChanges: reject blocked, risky or unknown fields
    S->>W: GET product (fresh, uncached)
    W-->>S: current product
    S-->>C: preview with a per-field diff, nothing written
    C-->>U: Show the preview and ask for approval
    alt User approves
        U->>C: Approve
        C->>S: webjaguar_update_product with dry_run=false
        S->>A: Save full snapshot of the current product
        S->>W: POST updateProduct (changed fields only)
        S->>W: GET product (read back)
        S-->>C: applied and not_applied lists, archive file name
        C-->>U: Report results, including any field that did not change
    else User declines
        C-->>U: Nothing written
    end

    Note over C,S: Undo: webjaguar_list_archives, then webjaguar_restore_product with the same dry_run gate
    Note over S,W: Errors return a redacted fail result; a missing SKU is refused before any write
```

Update this diagram when the install or configure steps, the write gate, the approval steps, or the verify and restore behavior changes.
