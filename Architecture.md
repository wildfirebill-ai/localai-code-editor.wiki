# Architecture

## Monorepo Structure

```
localai-code-editor/
├── apps/
│   ├── web/           → Vite + React SPA (editor UI)
│   └── desktop/       → Electron wrapper
├── packages/
│   ├── agent/         → LLM agent loop and tool dispatch
│   ├── git/           → Git operations (status, diff, commit)
│   ├── lsp/           → Language Server Protocol host
│   ├── mcp/           → Model Context Protocol client
│   ├── provider/      → LLM provider abstraction
│   ├── server/        → WebSocket server (RPC hub)
│   └── skills/        → Skill loader + builtin skills
├── Dockerfile         → Multi-stage Docker build
└── docker-compose.yml → Docker Compose config
```

## Data Flow

```
┌─────────────┐     WebSocket      ┌──────────────┐
│  React SPA  │ ◄──────────────►  │  Node Server  │
│  (Monaco)   │    JSON-RPC       │  (EditorServer)│
└─────────────┘                   └──────┬───────┘
                                         │
                    ┌────────────────────┼────────────────────┐
                    │                    │                    │
              ┌─────▼─────┐       ┌─────▼─────┐       ┌─────▼─────┐
              │   Agent   │       │    MCP    │       │    LSP    │
              │   Loop    │       │   Host    │       │   Host    │
              └─────┬─────┘       └─────┬─────┘       └─────┬─────┘
                    │                    │                    │
              ┌─────▼─────┐       ┌─────▼─────┐       ┌─────▼─────┐
              │  LLM API  │       │ MCP Tools │       │  Language │
              │ (Ollama)  │       │ (servers) │       │  Servers  │
              └───────────┘       └───────────┘       └───────────┘
```

## RPC Protocol

All client-server communication uses **JSON-RPC 2.0** over WebSocket.

### Request Format
```json
{ "jsonrpc": "2.0", "id": 1, "method": "skills.list", "params": {} }
```

### Response Format
```json
{ "jsonrpc": "2.0", "id": 1, "result": [...] }
```

### Error Format
```json
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -1, "message": "..." } }
```

## Key Components

| Component | Location | Purpose |
|-----------|----------|---------|
| `EditorServer` | `packages/server/src/server.ts` | WebSocket RPC hub |
| `AppProvider` | `apps/web/src/state.tsx` | React context for global state |
| `SkillStore` | `packages/skills/src/loader.ts` | Loads skills from 3 tiers |
| `McpHost` | `packages/mcp/src/` | Manages MCP server connections |
| `LanguageServerHost` | `packages/lsp/src/` | LSP process management |
| `GitService` | `packages/git/src/` | Git operations |

## Technology Choices

- **React** over Vue/Angular — largest ecosystem, team familiarity
- **Monaco Editor** — same editor as VS Code, battle-tested
- **WebSocket** over HTTP polling — real-time bidirectional communication
- **ESM** — modern module system, better tree-shaking
- **pnpm** — fast, disk-efficient package manager with workspace support
