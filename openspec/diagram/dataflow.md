# WebJaguar MCP - Data Flow

Runtime data flow for the VS Code extension and the stdio MCP server it starts. Who does what step by step: see `workflow.md`. The write sequence: see `product-write-flow.md`.

```mermaid
graph TD
    subgraph VSC["VS Code extension host"]
        Settings[("Settings: webjaguarMcp.profiles<br/>application scope, no secrets")]
        SecretStore[("Secret Storage<br/>API username and password per profile")]
        Ext["extension.ts activate()<br/>activateProvider()"]
        Prov["vscode/provider.ts<br/>provideMcpServerDefinitions()<br/>resolveMcpServerDefinition()"]
    end

    Host["MCP client<br/>VS Code or other MCP host"]

    subgraph SRV["MCP server process (dist/server.js, stdio)"]
        Cfg["config.ts loadConfig()<br/>WEBJAGUAR_* env vars"]
        Tools["tools.ts registerTools()<br/>read tools always<br/>update and restore only if WEBJAGUAR_ALLOW_WRITES"]
        Products["products.ts checkChanges()<br/>allow-list, risky and blocked fields"]
        Cli["client.ts WebJaguarClient<br/>Basic auth, .jhtm endpoints"]
        Http["core/http.ts HttpClient<br/>timeout, max concurrency"]
        Redact["core/redact.ts Redactor<br/>masks credentials in output and errors"]
        Res["core/result.ts<br/>ok, preview and fail results"]
    end

    Archive[("Local archive folder<br/>WEBJAGUAR_ARCHIVE_DIR<br/>one snapshot file per write")]
    Store["WebJaguar REST API<br/>store root + api/v1"]

    Settings -->|"profile name, store URL, flags"| Prov
    SecretStore -->|"credentials, once confirmed for this profile"| Prov
    Ext --> Prov
    Prov -->|"spawn with WEBJAGUAR_* env and secrets"| Cfg
    Host -->|"stdio: tools/list, tools/call"| Tools
    Cfg --> Tools
    Tools -->|"read tools call"| Cli
    Tools -->|"update and restore: check, snapshot, apply, verify"| Products
    Products -->|"current product (fresh read)"| Cli
    Products -->|"full snapshot before any write"| Archive
    Cli --> Http
    Http -->|"GET product, productSearch, categoryTree, order and customer endpoints"| Store
    Http -->|"POST updateProduct (changed fields only)"| Store
    Store -->|"JSON"| Http
    Http --> Cli
    Cli --> Res
    Res -->|"capped, redacted result"| Host
    Redact -.->|"scrubs messages"| Res
```

## Legend

- **Cylinders**: persistent stores (VS Code settings, Secret Storage, local archive folder, remote REST API)
- **Subgraphs**: process boundaries (VS Code extension host, MCP server process)
- **Dotted line**: redaction applied to every outgoing message

## Description

1. **Configuration**: profiles live in application-scoped settings. Credentials live only in VS Code Secret Storage. The provider passes the store URL and flags to the server as environment variables.
2. **Read path**: the MCP client calls a read tool over stdio. The tool calls `WebJaguarClient`, which sends a Basic-auth GET to the REST API. The result is capped and redacted before it returns.
3. **Write path**: `webjaguar_update_product` and `webjaguar_restore_product` only exist when product writes are enabled. They check fields, read the current product, save a snapshot to the archive folder, send the POST, and read the product back to verify each field.
4. **Errors**: config errors stop the server at startup. Tool errors come back as redacted fail results.

Update this diagram when the transport, credential storage, the write gate, the endpoints the client calls, or the archive and verify path changes.
