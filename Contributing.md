# Contributing

Thank you for your interest in contributing to LocalAI Code Editor!

## Getting Started

1. **Fork** the repository
2. **Clone** your fork:
   ```bash
   git clone https://github.com/<your-username>/localai-code-editor.git
   cd localai-code-editor
   ```
3. **Install** dependencies:
   ```bash
   pnpm install
   ```
4. **Create** a branch:
   ```bash
   git checkout -b feature/my-feature
   ```

## Development

### Build

```bash
pnpm build
```

### Type Check

```bash
pnpm typecheck
```

### Run Tests

```bash
pnpm test
```

### Start Development

```bash
# Browser
pnpm dev:server  # Terminal 1
pnpm dev:web     # Terminal 2

# Desktop
pnpm dev:desktop
```

## Pull Request Process

1. **Ensure** `pnpm typecheck` passes
2. **Update** README.md if adding features
3. **Update** ROADMAP.md with new status
4. **Update** CHANGELOG.md with changes
5. **Commit** with a descriptive message
6. **Push** and open a PR

### Commit Message Format

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add new feature
fix: resolve bug
docs: update documentation
refactor: improve code structure
test: add missing tests
chore: maintenance tasks
```

### PR Guidelines

- Keep PRs focused — one feature or fix per PR
- Include screenshots for UI changes
- Reference related issues
- Ensure CI passes before requesting review

## Code Style

### TypeScript
- Strict mode (`"strict": true`)
- No `any` types — use `unknown` or proper types
- Use `import type` for type-only imports
- ESM modules only

### React
- Functional components only
- Use `useState`/`useContext` for state
- CSS in `index.css` — no CSS-in-JS

### Commits
- Conventional Commits format
- One logical change per commit
- Reference issues with `#123`

## Adding Skills

1. Create `packages/skills/builtin/<skill-name>/SKILL.md`
2. Add frontmatter with name, description, and category
3. Write clear instructions for the agent
4. Test by enabling the skill in the Skills panel

## Adding MCP Servers

1. Add entry to `apps/web/src/mcp-registry.ts`
2. Follow the `McpServerRegistryEntry` interface
3. Test by installing from the Discover tab

## Reporting Issues

- Use [GitHub Issues](https://github.com/wildfirebill-ai/localai-code-editor/issues)
- Include steps to reproduce
- Include your environment (OS, Node version, LLM provider)
- Attach screenshots if applicable

## Code of Conduct

Be respectful and constructive. See [CODE_OF_CONDUCT.md](https://github.com/wildfirebill-ai/localai-code-editor/blob/main/CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](https://github.com/wildfirebill-ai/localai-code-editor/blob/main/LICENSE).
