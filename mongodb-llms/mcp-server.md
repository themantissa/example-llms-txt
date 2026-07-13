# MongoDB MCP Server Reference

> The MongoDB MCP Server is the official Model Context Protocol (MCP) implementation that connects any MongoDB deployment to MCP-compatible AI clients, agents, and IDEs. It lets LLMs interact with MongoDB data and perform database operations using natural language, and gives coding agents direct schema and data context for accurate code generation.

## Core Docs

- [MCP Server Home](https://www.mongodb.com/docs/mcp-server/)
- [Overview](https://www.mongodb.com/docs/mcp-server/overview/)
- [Get Started](https://www.mongodb.com/docs/mcp-server/get-started/)
- [Supported Tools](https://www.mongodb.com/docs/mcp-server/supported-tools/)
- [Configuration Reference](https://www.mongodb.com/docs/mcp-server/configuration/)
- [Security Best Practices](https://www.mongodb.com/docs/mcp-server/security-best-practices/)
- [GitHub Repository](https://github.com/mongodb-js/mongodb-mcp-server)
- [Product Page](https://www.mongodb.com/products/tools/mcp-server)

---

## What It Does

The MCP Server exposes MongoDB capabilities as MCP tools that any MCP client can invoke:
- **Data exploration**: List databases, collections, schemas, and sample documents.
- **CRUD and aggregation**: Query, insert, update, and delete documents in natural language.
- **Index management**: Create and manage regular and vector search indexes.
- **Atlas administration**: Manage clusters, users, projects, and access control (requires Atlas service account).
- **Performance Advisor**: Get index suggestions based on query patterns (Atlas only).
- **Local cluster management**: Create and manage local Atlas deployments.
- **Code generation**: Provide schema context to agents for accurate, hallucination-free code generation.

---

## Supported Deployments

The MCP Server connects to any MongoDB deployment:
- MongoDB Atlas (recommended)
- MongoDB Atlas Local (local Atlas via Atlas CLI)
- MongoDB Community Edition
- MongoDB Enterprise Advanced

**Setting up a local Atlas deployment for development** (no cloud account needed):
- [Create a Local Atlas Deployment (Atlas CLI)](https://www.mongodb.com/docs/atlas/cli/current/atlas-cli-deploy-local/): Single-node replica set on your local machine. Supports Atlas Search and Vector Search.
- [Create a Local Atlas Deployment with Docker](https://www.mongodb.com/docs/atlas/cli/current/atlas-cli-deploy-docker/): Run local Atlas in a container for reproducible dev environments.
- [Use Atlas Search and Vector Search with a Local Deployment](https://www.mongodb.com/docs/atlas/cli/current/atlas-cli-deploy-fts/): Create search indexes and run queries locally before deploying to Atlas.

---

## Prerequisites

- Node.js 18 or later
- `npx` (included with Node.js/npm)
- A MongoDB connection string **or** Atlas service account credentials

**For Atlas-specific tools** (cluster management, Performance Advisor):
- Atlas service account Client ID and Client Secret
  - Docs: https://www.mongodb.com/docs/atlas/security/service-accounts/

---

## Installation and Configuration

The recommended approach is to use the setup utility, which generates the configuration file for your AI client.

```bash
npx mongodb-mcp-server setup
```

This prompts you for:
1. AI client (Claude, Cursor, VS Code, Windsurf, etc.)
2. Read-only mode preference
3. Connection string
4. Atlas service account credentials (optional, for Atlas tools)

The utility writes a JSON configuration file that your AI client reads to start the MCP Server.

**Manual configuration** (example for Claude Desktop `claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "mongodb": {
      "command": "npx",
      "args": ["-y", "mongodb-mcp-server"],
      "env": {
        "MDB_MCP_CONNECTION_STRING": "mongodb+srv://user:pass@cluster.mongodb.net/",
        "MDB_MCP_READ_ONLY": "false"
      }
    }
  }
}
```

**With Atlas service account**:
```json
{
  "mcpServers": {
    "mongodb": {
      "command": "npx",
      "args": ["-y", "mongodb-mcp-server"],
      "env": {
        "MDB_MCP_CONNECTION_STRING": "mongodb+srv://user:pass@cluster.mongodb.net/",
        "MDB_MCP_ATLAS_CLIENT_ID": "your-client-id",
        "MDB_MCP_ATLAS_CLIENT_SECRET": "your-client-secret"
      }
    }
  }
}
```

---

## Environment Variables / Configuration Options

| Variable | Description |
|---|---|
| `MDB_MCP_CONNECTION_STRING` | MongoDB connection string (SRV or standard format) |
| `MDB_MCP_ATLAS_CLIENT_ID` | Atlas service account client ID (for Atlas tools) |
| `MDB_MCP_ATLAS_CLIENT_SECRET` | Atlas service account client secret (for Atlas tools) |
| `MDB_MCP_READ_ONLY` | Set to `"true"` to disable write operations |
| `MDB_MCP_TELEMETRY` | Set to `"disabled"` to opt out of telemetry |
| `MDB_MCP_LOG_PATH` | Path for MCP Server log output |

Full configuration reference: https://www.mongodb.com/docs/mcp-server/configuration/

---

## Transport Protocols

### STDIO (default)
Standard input/output. Best for IDE and desktop AI client integrations (Claude Desktop, Cursor, VS Code, Windsurf). Each AI client manages the MCP Server process.

### Streamable HTTP
For running the MCP Server as a standalone service accessible to multiple clients or agents over the network.

```bash
npx -y mongodb-mcp-server --transport streamableHttp --port 8080
```

- Use for remote deployments, CI/CD pipelines, and multi-user/multi-agent setups.
- Requires authentication and security hardening before exposing on a network — see Security below.
- Docs: https://www.mongodb.com/docs/mcp-server/configuration/standalone-service/

---

## Available Tools (Summary)

The MCP Server exposes these tool categories to MCP clients:

### Database Operations
- List databases and collections
- Get collection schemas and sample documents
- Run CRUD operations: find, insert, update, delete
- Run aggregation pipelines
- Create and manage indexes (regular and vector)
- Watch change streams

### Atlas Operations (requires service account)
- List and manage Atlas organizations, projects, and clusters
- Create, pause, and resume clusters
- Manage database users and network access
- View and configure Atlas Search and Vector Search indexes
- Access Performance Advisor: `listClusterSuggestedIndexes()`, slow query logs

### Local Development
- Create and manage local Atlas clusters (no separate MongoDB install needed)
- Delete local deployments when done

### Embedding Generation (via Voyage AI)
- `insertMany` with automatic embedding generation for fields with vector search indexes.

Full tool list: https://www.mongodb.com/docs/mcp-server/supported-tools/

---

## Security

### Local Deployment (STDIO)
- Credentials stored in local config files or environment variables — you manage security.
- Scope access to only the databases and users needed.
- Use read-only mode for exploration: `MDB_MCP_READ_ONLY=true`

### Remote Deployment (Streamable HTTP)
Running the MCP Server as a network-accessible service requires additional hardening:

1. **Authentication**: The MCP Server itself does not include inbound auth — you must add it via an API gateway, reverse proxy (e.g., Nginx), or OAuth2 layer.
2. **TLS**: Use HTTPS/TLS in front of the MCP Server. Never expose plain HTTP on the network.
3. **Network isolation**: Deploy behind a firewall or in a private network. Restrict access to trusted clients only.
4. **Rate limiting**: Implement rate limiting at the proxy layer.
5. **Secrets management**: Never embed connection strings in config files checked into source control. Use environment variables or a secrets manager.

Docs: https://www.mongodb.com/docs/mcp-server/security-best-practices/

### Database User Permissions
The database user in your connection string should have only the permissions required:
- Read-only exploration: use a `read` role.
- Application development: use `readWrite` on the specific database.
- Avoid `atlasAdmin` in MCP Server connection strings.

---

## Local vs. Remote Deployment Summary

| | Local (STDIO) | Remote (Streamable HTTP) |
|---|---|---|
| Who runs the server | AI client (per session) | Dedicated server process |
| Multi-user | No | Yes |
| Auth to MCP Server | Not needed (managed by AI client) | Required (configure yourself) |
| Best for | Developer IDE use | Shared agents, CI/CD, multi-user |
| Setup complexity | Low | Higher |

---

## Sample Prompts

Once connected, use natural language prompts in your AI client:

```
# Data exploration
"Show me the schema of the orders collection in mydb"
"What indexes exist on the users collection?"
"Find the 5 most recent orders for customer ID abc123"

# Atlas administration
"List all my Atlas clusters and their current status"
"Create a new database user with read-only access to mydb"
"What indexes does the Performance Advisor recommend for my cluster?"

# Code generation
"Generate a Node.js function to query all active users with their most recent order"
"Write a Python aggregation pipeline that calculates monthly revenue by product category"

# Vector search
"Create a vector search index on the embedding field in the articles collection"
"Find the 10 most semantically similar articles to this text: [...]"
```

---

## Agent Skills (Bundles)

MongoDB provides pre-built agent skill bundles that include the MCP Server plus common task definitions for agent frameworks.
- Docs: https://www.mongodb.com/docs/mcp-server/agent-skills/

---

## Compatibility

The MCP Server works with any MCP-compatible client, including:
- Claude (Desktop, claude.ai with MCP enabled)
- GitHub Copilot (VS Code)
- Cursor
- Windsurf
- Any agent built with the MCP SDK

---

## Further Reading

- [MCP Protocol Specification](https://modelcontextprotocol.io/)
- [MCP Server GitHub](https://github.com/mongodb-js/mongodb-mcp-server) — issues, releases, source
- [What's New in MongoDB MCP Server (Winter 2026)](https://www.mongodb.com/company/blog/product-release-announcements/whats-new-mongodb-mcp-server-winter-2026-edition)
- [MongoDB MCP Server GA Announcement](https://www.mongodb.com/products/updates/mongodb-mcp-server-generally-available/)
