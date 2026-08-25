# Building from Source

## Prerequisites

- **Node.js 22+**
- **pnpm 10+**
- **Git**

## Clone and Install

```bash
git clone https://github.com/wildfirebill-ai/localai-code-editor.git
cd localai-code-editor
pnpm install
```

## Build Commands

```bash
# Build everything (packages + web + desktop)
pnpm build

# Build specific targets
pnpm --filter @localai/web build      # Web UI only
pnpm --filter @localai/desktop build   # Desktop Electron

# Type checking (no emit)
pnpm typecheck

# Lint
pnpm lint

# Tests
pnpm test
```

## Development

### Browser Development

Run the server and web UI separately:

```bash
# Terminal 1 — Backend server
pnpm dev:server

# Terminal 2 — Frontend dev server (Vite)
pnpm dev:web
```

Open `http://localhost:5173`.

### Desktop Development

```bash
pnpm dev:desktop
```

This starts Electron with hot reload.

### Server Only

```bash
pnpm dev:server
```

Server runs at `http://localhost:4801`.

## Project Structure

### Packages

| Package | Path | Build Command | Output |
|---------|------|---------------|--------|
| `@localai/agent` | `packages/agent/` | `tsc` | `dist/` |
| `@localai/git` | `packages/git/` | `tsc` | `dist/` |
| `@localai/lsp` | `packages/lsp/` | `tsc` | `dist/` |
| `@localai/mcp` | `packages/mcp/` | `tsc` | `dist/` |
| `@localai/provider` | `packages/provider/` | `tsc` | `dist/` |
| `@localai/server` | `packages/server/` | `tsc` + `esbuild` | `dist/` + `dist-server/` |
| `@localai/skills` | `packages/skills/` | `tsc` | `dist/` |

### Apps

| App | Path | Dev Command | Build Command |
|-----|------|-------------|---------------|
| Web | `apps/web/` | `pnpm dev` | `vite build` |
| Desktop | `apps/desktop/` | `pnpm dev` | `electron-builder` |

## Desktop Packaging

Build distributable packages for each platform:

```bash
# Windows (NSIS installer + zip)
pnpm --filter @localai/desktop dist:win

# macOS (DMG + zip)
pnpm --filter @localai/desktop dist:mac

# Linux (AppImage + deb + tar.gz)
pnpm --filter @localai/desktop dist:linux
```

Output goes to `apps/desktop/dist/`.

## Server Bundle

The server can be bundled into a single CJS file for Docker:

```bash
pnpm --filter @localai/server build:bundle
```

This produces `packages/server/dist-server/index.cjs` — a dependency-free bundle.

## IDE Setup

### VS Code / Zed

The project includes `.zed/settings.json` with recommended settings. For VS Code:

1. Install the TypeScript extension
2. Open the monorepo root
3. TypeScript should auto-detect all projects

### Recommended Extensions

- TypeScript and JavaScript Language Features
- ESLint
- Prettier
- GitLens
