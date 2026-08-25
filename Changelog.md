# Changelog

See [CHANGELOG.md](https://github.com/wildfirebill-ai/localai-code-editor/blob/main/CHANGELOG.md) for the full version history.

## Recent Releases

### v0.2.2 (2026-08-25)
- Custom System Prompt Variables: `{{workspace}}`, `{{git_branch}}`, `{{date}}`, `{{time}}`, `{{weekday}}`
- Agent Conversation Export: download chat as Markdown or JSON
- Tool Description Customization: edit MCP tool descriptions per workspace
- Agent Token Usage Dashboard: visual input/output bar with cost estimate
- Update Checker: check GitHub releases API for new versions
- Auto-update Schedule: configurable checkbox for startup update checks
- Agent Memory: persistent notes in `.localai/memory/` with categories

### v0.2.1 (2026-08-25)
- Agent Skills Marketplace with 18 curated skills
- Docker-in-Docker Sandbox for safe code execution
- Agent System Prompt Tuning UI with presets
- Skill Auto-Application based on workspace context
- Enhanced MCP Tool Discovery with search and grouping

### v0.2.0 (2026-08-23)
- MCP Server Discovery with 15+ curated servers
- Agent Task History with replay
- Model Comparison side-by-side
- Terminal Integration
- Git Blame Annotations
- Editor Settings UI
- Code Formatting and Auto-save

### v0.1.x (2026-08-20–23)
- Core editor with Monaco
- AI agent loop with tool dispatch
- MCP client (stdio, HTTP, SSE)
- Agent skills system
- LSP IntelliSense
- Git panel
- Multi-platform builds (Win/Mac/Linux/Docker)
