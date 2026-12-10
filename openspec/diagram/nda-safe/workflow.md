# MCP Extension - User Workflow (NDA-safe)

> Sanitized for external sharing: generic names only. Internal source: ../workflow.md. Regenerate when the source changes.

How a person installs and configures the extension in VS Code, and how an MCP client uses its tools, including the read and write (preview, approve, apply) paths.

## Install and configure

```mermaid
flowchart TD
    A["Install the extension (VSIX)"] --> B["Command: MCP Extension - Add or Edit Profile"]
    B --> C["Enter profile name and site URL<br/>optional environment label and extra writable fields"]
    C --> D["Settings saved: profiles setting<br/>user level only, no credentials"]
    B --> E["Password-style input boxes:<br/>API username, then API password"]
    E --> F[("VS Code Secret Storage<br/>plus fingerprint of the profile settings")]
    D --> G{"Profile has a name and a site URL?"}
    G -->|No| H["Server not offered to the MCP client"]
    G -->|Yes| I["Server listed as MCP server (profile name)"]
    I --> J{"Stored credentials present and fingerprint matches?"}
    J -->|No| K["Prompt for username and password again"]
    K --> F
    F --> J
    J -->|Yes| L["Start the server process with its env vars"]
    L --> M{"Config valid?<br/>site URL, API path, field names, numbers"}
    M -->|No| N["Fatal error on stderr, process exits 1"]
    M -->|Yes| O["Tools offered to the MCP client"]
    O --> P{"Writes flag set to true?"}
    P -->|No| Q["Read-only tool set"]
    P -->|Yes| R["Read tools plus update and restore item tools"]
    B -.->|"Clear Stored Credentials command"| F
```

## Using the tools

```mermaid
sequenceDiagram
    actor U as User
    participant C as MCP client (chat agent)
    participant S as MCP server
    participant W as E-commerce platform API
    participant A as Local archive folder

    U->>C: Ask for item, order or customer information (read)
    C->>S: tools/call search_products tool
    S->>W: GET search endpoint (Basic auth)
    W-->>S: JSON
    S-->>C: capped, redacted result
    C-->>U: Answer

    U->>C: Change item fields (write request)
    C->>S: update_product tool (sku, changes) with dry_run default true
    S->>S: check: reject blocked, risky or unknown fields
    S->>W: GET item (fresh, uncached)
    W-->>S: current item
    S-->>C: preview with a per-field diff, nothing written
    C-->>U: Show the preview and ask for approval
    alt User approves
        U->>C: Approve
        C->>S: update_product tool with dry_run=false
        S->>A: Save full snapshot of the current item
        S->>W: POST update endpoint (changed fields only)
        S->>W: GET item (read back)
        S-->>C: applied and not_applied lists, archive file name
        C-->>U: Report results, including any field that did not change
    else User declines
        C-->>U: Nothing written
    end

    Note over C,S: Undo: list_archives tool, then restore_product tool with the same dry_run gate
    Note over S,W: Errors return a redacted fail result; a missing SKU is refused before any write
```

Update this diagram when the install or configure steps, the write gate, the approval steps, or the verify and restore behavior changes.
