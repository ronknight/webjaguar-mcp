# MCP Extension - Data Flow (NDA-safe)

> Sanitized for external sharing: generic names only. Internal source: ../dataflow.md. Regenerate when the source changes.

Runtime data flow for an IDE extension and the stdio MCP server it starts. Step-by-step use: see the workflow copy. The write sequence: see the product write flow copy.

```mermaid
graph TD
    subgraph VSC["VS Code extension host"]
        Settings[("Settings: profiles<br/>application scope, no secrets")]
        SecretStore[("Secret Storage<br/>username and password per profile")]
        Ext["Extension activate()<br/>provider registration"]
        Prov["Provider<br/>provide and resolve server definitions"]
    end

    Host["MCP client<br/>VS Code or other MCP host"]

    subgraph SRV["MCP server process (stdio)"]
        Cfg["Config loader<br/>server env vars"]
        Tools["Tool registry<br/>read tools always<br/>update and restore only if writes enabled"]
        Products["Field check<br/>allow-list, risky and blocked fields"]
        Cli["API client<br/>Basic auth, endpoint calls"]
        Requester["Request helper<br/>timeout, max concurrency"]
        Redact["Redactor<br/>masks credentials in output and errors"]
        Res["Result builder<br/>ok, preview and fail results"]
    end

    Archive[("Local archive folder<br/>one snapshot file per write")]
    Store["E-commerce platform API<br/>REST endpoints"]

    Settings -->|"profile name, site URL, flags"| Prov
    SecretStore -->|"credentials, once confirmed for this profile"| Prov
    Ext --> Prov
    Prov -->|"start server with its env vars and secrets"| Cfg
    Host -->|"stdio: tools/list, tools/call"| Tools
    Cfg --> Tools
    Tools -->|"read tools call"| Cli
    Tools -->|"update and restore: check, snapshot, apply, verify"| Products
    Products -->|"current item (fresh read)"| Cli
    Products -->|"full snapshot before any write"| Archive
    Cli --> Requester
    Requester -->|"GET read endpoints: item, search, categories, orders, customers"| Store
    Requester -->|"POST update endpoint (changed fields only)"| Store
    Store -->|"JSON"| Requester
    Requester --> Cli
    Cli --> Res
    Res -->|"capped, redacted result"| Host
    Redact -.->|"scrubs messages"| Res
```

## Legend

- **Cylinders**: persistent stores (VS Code settings, Secret Storage, local archive folder, remote API)
- **Subgraphs**: process boundaries (VS Code extension host, MCP server process)
- **Dotted line**: redaction applied to every outgoing message

## Description

1. **Configuration**: profiles live in application-scoped settings. Credentials live only in VS Code Secret Storage. The provider passes the site URL and flags to the server as environment variables.
2. **Read path**: the MCP client calls a read tool over stdio. The tool calls the API client, which sends a Basic-auth GET to the platform API. The result is capped and redacted before it returns.
3. **Write path**: the update and restore tools only exist when writes are enabled. They check fields, read the current item, save a snapshot to the archive folder, send the POST, and read the item back to verify each field.
4. **Errors**: config errors stop the server at startup. Tool errors come back as redacted fail results.

Update this diagram when the transport, credential storage, the write gate, the endpoints the client calls, or the archive and verify path changes.
