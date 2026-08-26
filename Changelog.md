# Changelog

See [CHANGELOG.md](https://github.com/wildfirebill-ai/localai-code-editor/blob/main/CHANGELOG.md) for the full version history.

## Recent Releases

### v0.2.7 (2026-08-26)
- Theme Switcher: light, dark, high-contrast, system
- Release Notes: view in modal instead of browser
- Skill Versioning: semver in frontmatter
- Skill Search: skills.search RPC

### v0.2.6 (2026-08-26) — includes v0.2.4 + v0.2.5
- Find & Replace with regex, case-sensitive, whole-word
- Debug Console with real-time logs, filtering, and server info
- Bracket Matching & Auto-close with colorized pair highlighting
- Multi-cursor Editing: Ctrl+D next occurrence, Alt+Click add cursor
- Code Folding: indentation-based with hover controls
- MCP Auto-reconnect, Health Check, Tool Retry, Server Logs, Config Export
- File Encoding Detection, Breadcrumbs

### v0.2.3 (2026-08-25)
- Git Stash: stash, pop, list, and drop from the Git panel
- Interactive Commit Editor: modal editor for commit messages
- Commit History Viewer: log with author, date, and inline diff preview
- Branch Comparison: diff two branches side-by-side
- Fix: skip .dart_tool, Pods, .gradle in file explorer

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
