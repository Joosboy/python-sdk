# Instructions

Servers can provide system-level instructions to a client (and, through it, the model) at connection time. 

Instructions are a powerful mechanism to guide the LLM on how to compose the server's tools, understand custom namespaces, or satisfy prerequisites before invoking specific endpoints. This helps address requests for tool bundling, groupings, or namespace patterns without needing extensions to the MCP protocol itself.

---

## Setting Server Instructions

You specify instructions when initializing your `MCPServer` instance via the `instructions` parameter:

```python
from mcp.server import MCPServer

mcp = MCPServer(
    "GitHub Server",
    instructions="""
    This server provides tools for interacting with GitHub repositories.
    
    Guidelines for tool usage:
    1. Before creating a issue with `github_create_issue`, always check if a similar issue already exists using `github_search_issues`.
    2. When referencing issues or pull requests, always use the full repository name format (e.g., 'owner/repo').
    3. Do not attempt to modify production repositories unless the user explicitly requests it.
    """
)
```

---

## How It Works

When an MCP client initiates the connection handshake, it performs an initialization request. The server returns its capabilities and metadata in the `InitializeResult` response. 

The `instructions` string is included in this metadata block. Connected applications (like Claude Desktop or other LLM orchestrators) read these instructions and append them to the system prompt or agent context, ensuring the model understands the guidelines before invoking any server tools.

---

## Examples

### 1. Tool Bundling and Ordering Constraints

If your server has tools that must be used in a specific sequence, you can use instructions to enforce this behavior:

```python
from mcp.server import MCPServer

mcp = MCPServer(
    "Database Manager",
    instructions="""
    You are a database assistant.
    - Always begin by calling `db_connect` to obtain a session identifier.
    - You must pass this session identifier to all subsequent queries.
    - When you are finished, always call `db_disconnect` to release resources.
    """
)
```

### 2. Namespace & Tool Grouping Guidance

Since MCP exposes all tools flatly at the top level, you can use a prefix naming convention for namespaces and document it in the server instructions:

```python
from mcp.server import MCPServer

mcp = MCPServer(
    "Ecosystem Server",
    instructions="""
    This server contains tools partitioned into two namespaces:
    
    1. `weather_*` namespace (e.g., `weather_get_forecast`):
       - Use these tools to query current atmospheric data.
    2. `geo_*` namespace (e.g., `geo_resolve_coords`):
       - Use these tools to resolve location queries.
       - Always resolve coordinates using `geo_resolve_coords` before calling `weather_get_forecast` if the user only provides a city name.
    """
)
```
