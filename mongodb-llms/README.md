# MongoDB llms.txt

This directory contains agent-optimized documentation files for MongoDB, following the [llms.txt standard](https://llmstxt.org/).

## Purpose

These files are designed to give AI coding agents, LLMs, and MCP clients accurate, navigable context for building applications with MongoDB — without requiring them to crawl the full documentation site.

## File Index

| File | Contents |
|---|---|
| `llms.txt` | Root index — core concepts, entry points, and links to all sub-files |
| `ai.md` | AI integration reference: Vector Search, RAG, agentic patterns, framework integrations |
| `mcp-server.md` | MongoDB MCP Server: installation, configuration, tools, security |
| `drivers.md` | Official drivers for Node.js, Python, Go, Java, C#, and more; CRUD examples |
| `data-modeling.md` | Document model, embedding vs. referencing, schema design patterns, validation |
| `indexes.md` | Index types, creation, management, query optimization |
| `atlas-search.md` | Atlas Search (full-text) and Atlas Vector Search: index creation, query syntax, hybrid search |
| `security.md` | Authentication, RBAC, network isolation, encryption, in-use encryption |

## Deployment

Place `llms.txt` at `https://www.mongodb.com/llms.txt` and the sub-files at the corresponding paths (e.g., `https://www.mongodb.com/ai.md`), or serve them from a dedicated path like `https://www.mongodb.com/llms/ai.md`.

Update the sub-file links in `llms.txt` to reflect the final deployed URLs.

## Maintenance

These files should be updated when:
- New drivers or major driver versions are released.
- Atlas Search or Vector Search features change significantly.
- New AI framework integrations are added.
- MCP Server tools or configuration options change.
- Authentication or security options are updated.

## Contributing

Submit issues or PRs to update outdated links, add new framework integrations, or improve code examples.
