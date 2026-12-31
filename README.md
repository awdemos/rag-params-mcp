# rag-params-mcp

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/awdemos)

A small Rust program that speaks MCP (Model Context Protocol) over stdio. It lets an AI coding client query a separate [rag-params-finder](https://github.com/awdemos/rag-params-finder) HTTP API for previously indexed sessions and prompts, instead of re-reading chat history.

## What It Does

rag-params-mcp is a thin bridge. It registers search and indexing operations as MCP tools, then forwards the actual work to the rag-params-finder backend over HTTP. All storage and vector search live in that backend, not here.

Two terms from the backend are worth defining up front:

- A **session chunk** is one indexed piece of a past coding session, such as a message, an error, a todo, a decision, or a file change.
- A **prompt library** is a named collection of indexed prompt documents.

The client launches this process and talks to it over standard input and output using JSON-RPC 2.0, which is what MCP uses on the wire.

## Tools

The server exposes search and indexing operations. The authoritative list is whatever the server reports to the client at runtime, so check your client's tool list if you need exact names.

| Tool | Description |
|------|-------------|
| `search_sessions` | Semantic search over indexed session chunks |
| `search_prompts` | Semantic search over indexed prompt libraries |
| `cross_library_search` | Search sessions and prompts in one call |
| `index_session_chunk` | Index a single session chunk |
| `index_prompt` | Index a single prompt document |
| `render_prompt` | Render a prompt template with variable substitution |
| `list_sessions` | List indexed session IDs |
| `list_libraries` | List prompt library IDs |

## Quick Start

```bash
git clone https://github.com/awdemos/rag-params-mcp
cd rag-params-mcp
cargo build --release
./target/release/rag-params-mcp
```

The backend URL is read from `RAG_PARAMS_API_URL` and falls back to `http://localhost:8001`:

```bash
RAG_PARAMS_API_URL=http://localhost:8001 ./target/release/rag-params-mcp
```

If you need to confirm the exact variable name or fallback, `src/main.rs` is the single source of truth.

## Configure in OpenCode

Any MCP-compatible client works, including OpenCode, Claude Code, and Cursor. For OpenCode, add an entry to your config file:

```json
{
  "mcp": {
    "rag-params-mcp": {
      "type": "local",
      "command": ["/absolute/path/to/rag-params-mcp/target/release/rag-params-mcp"],
      "enabled": true
    }
  }
}
```

The command array must contain the absolute path to the built binary. Config file location and key names vary by client and version, so check your client's own MCP documentation before copying this snippet.

## Requirements

To build and run this server:

- A recent stable Rust toolchain. The crate uses edition 2021 and does not pin a minimum compiler version.
- `cargo`, which comes with Rust.

To get useful results:

- A running rag-params-finder API. Its setup, including the storage and vector index requirements, is documented in that repository.

## Architecture

```
┌─────────────┐     stdio (MCP)      ┌─────────────────┐     HTTP      ┌──────────────────┐
│   OpenCode  │ ◄──────────────────► │  rag-params-mcp │ ◄──────────► │ rag-params-finder │
│   (Client)  │   JSON-RPC 2.0       │  (This Server)  │              │   (FastAPI)       │
└─────────────┘                      └─────────────────┘              └──────────────────┘
                                                                            │
                                                                            ▼
                                                                     ┌─────────────┐
                                                                     │ MongoDB Atlas │
                                                                     │ Vector Search │
                                                                     └─────────────┘
```

## Logging

The crate depends on `tracing-subscriber` with the `env-filter` feature, so log output can be filtered by environment variable. See `src/main.rs` for the variable it reads.

## Contributing

`AGENTS.md` covers working in this repository with coding agents.

## License

See the [LICENSE](LICENSE) file for the license text and copyright holder.
