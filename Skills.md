# Skills

## What Are Skills?

Skills are markdown files that teach the agent how to perform specific tasks. Each skill contains instructions, patterns, and best practices that the agent loads on demand.

## Built-in Skills

The editor ships with **50+ skills** across these categories:

| Category | Skills | Examples |
|----------|--------|----------|
| Git | 3 | commit, branch-cleanup |
| Backend | 2 | api-endpoint-add, db-migration |
| Frontend | 3 | accessibility-fix, component-extract, css-debug |
| DevOps | 2 | ci-fix, docker-debug |
| Testing | 1 | coverage-gap |
| Security | 2 | security-check, auth-flow-audit |
| Quality | 2 | code-review-fix, dead-code-remove |
| Performance | 2 | bundle-shrink, performance-profile |
| Docs | 2 | adr-write, changelog-update |

## Skill Format

Each skill is a directory containing `SKILL.md`:

```
.localai/skills/my-skill/
└── SKILL.md
```

### SKILL.md Structure

```markdown
---
name: my-skill
description: What this skill does and when to use it
category: quality
---

Instructions for the agent:

1. **Step one**: ...
2. **Step two**: ...
3. **Verification**: ...
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier |
| `description` | Yes | When to activate this skill |
| `category` | No | Classification (git, backend, frontend, etc.) |

## Skill Tiers

Skills are loaded in precedence order:

1. **Builtin** (`packages/skills/builtin/`) — shipped with the app
2. **User** (`~/.localai/skills/`) — global across all projects
3. **Project** (`.localai/skills/`) — workspace-specific, highest priority

A project skill with the same name as a builtin skill overrides it.

## Skill Marketplace

The Skills panel has two tabs:

- **Installed** — shows all loaded skills with enable/disable controls
- **Discover** — browse 18 curated skills by category

### Installing Skills

1. Open the Skills panel (🧠 icon in activity bar)
2. Click "Discover" tab
3. Browse or search for a skill
4. Click "Install" to add it to your project

### Creating Custom Skills

1. Create a directory: `.localai/skills/my-skill/`
2. Add `SKILL.md` with frontmatter and instructions
3. The skill appears automatically in the Installed tab

## Skill Auto-Application

The editor suggests relevant skills based on your workspace:

- **Frontend projects** (React, Vue, etc.) → frontend, quality skills
- **Backend projects** (API, server) → backend, security skills
- **DevOps projects** (CI, Docker) → devops, docker skills
- **Unknown projects** → quality, security skills (fallback)

Suggestions appear as quick-install buttons in the Installed tab.

## Toggling Skills

Skills can be enabled or disabled per workspace:

- **Enabled** — skill instructions are available to the agent
- **Disabled** — skill is loaded but not used

Toggle in the Skills panel or via the `skills.setEnabled` RPC.
