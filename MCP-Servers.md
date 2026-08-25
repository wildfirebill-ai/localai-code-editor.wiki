# MCP Servers

## What is MCP?

The **Model Context Protocol (MCP)** is an open standard that lets AI agents connect to external tools and data sources. It provides a unified interface for the agent to interact with databases, APIs, filesystems, and more.

## Supported Transports

| Transport | Use Case | Example |
|-----------|----------|---------|
| **stdio** | Local process | `npx @modelcontextprotocol/server-filesystem` |
| **HTTP** | Remote server | `http://localhost:3000/mcp` |
| **SSE** | Server-Sent Events | `http://localhost:3000/sse` |

## Built-in Registry

The editor includes a curated registry of **15+ MCP servers**:

### Filesystem
- **Filesystem** — read, write, and search local files

### Git
- **Git** — read and write Git repositories
- **GitHub** — access repositories, issues, and PRs

### Database
- **PostgreSQL** — query and manage PostgreSQL databases
- **SQLite** — query SQLite databases
- **Redis** — interact with Redis

### Web
- **Web Fetch** — fetch and extract web content
- **Brave Search** — web search via Brave API

### Cloud
- **AWS** — manage AWS resources
- **Kubernetes** — manage K8s clusters

### AI
- **Hugging Face** — access models, datasets, and spaces

### Utility
- **Memory** — persistent memory across sessions
- **Sequential Thinking** — step-by-step reasoning

## Connecting a Server

### From the Registry

1. Open Settings → MCP Servers → Discover tab
2. Find the server you want
3. Click "Install" to connect
4. Configure any required environment variables

### Manual Connection

1. Open Settings → MCP Servers → Installed tab
2. Click "+ Add Server"
3. Enter name, type (stdio/http/sse), and connection details
4. Click "Connect"

## Managing Connections

### Installed Tab

- View all connected servers with status indicators
- Green dot = connected, Red dot = disconnected
- Click "Disconnect" to remove a server
- Tool count shown for each server

### Connected Tools

All tools from connected MCP servers appear in Settings → Connected Tools:

- **Searchable** — filter by name, description, or server
- **Grouped by server** — expand/collapse server sections
- **Descriptions** — hover to see what each tool does

## MCP Server Examples

### Connect to a Local Database

```bash
# PostgreSQL
npx -y @modelcontextprotocol/server-postgres postgresql://localhost:5432/mydb

# SQLite
npx -y @modelcontextprotocol/server-sqlite /path/to/database.db
```

### Connect to GitHub

```bash
export GITHUB_TOKEN=ghp_xxx
npx -y @modelcontextprotocol/server-github
```

### Custom HTTP Server

```
Type: HTTP
URL: http://localhost:9000/mcp
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Server won't connect | Check the command and arguments are correct |
| Tools not showing | Ensure the server is connected (green dot) |
| Permission errors | Check environment variables and file permissions |
| Timeout | Some servers need time to start — try again in a few seconds |
