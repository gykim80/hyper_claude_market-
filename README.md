# HyperClaude Market

Community skill registry for [HyperClaude](https://github.com/andrewkim-gif) — the AI-powered development framework.

## What is a Skill?

A skill is a markdown prompt file (`.md`) that extends Claude Code with specialized workflows.
Installed skills become slash commands you can run directly in HyperClaude GUI or Claude Code CLI.

## Registry Structure

```
registry.json                          # Main index (fetched by HyperClaude app)
skills/
  {author}/
    {skill-name}/
      SKILL.md                         # Skill prompt file
      meta.json                        # (optional) extra metadata
```

## Available Skills

| Skill | Author | Category | Description |
|-------|--------|----------|-------------|
| `/code-review` | andrewkim | quality | Deep PR & code analysis |
| `/pr-helper` | andrewkim | operations | Auto-generate PR descriptions |
| `/commit-helper` | andrewkim | operations | Conventional Commits message generator |
| `/sql-optimizer` | andrewkim | development | SQL query performance optimization |
| `/api-mocker` | andrewkim | development | Mock server & fixture generator |

## How to Submit a Skill

1. Fork this repo
2. Create `skills/{your-github-username}/{skill-name}/SKILL.md`
3. Add your skill entry to `registry.json`
4. Open a Pull Request

### SKILL.md Frontmatter

```yaml
---
name: skill-name
version: 1.0.0
description: "One-line description"
author: your-github-username
tags: [tag1, tag2]
---
```

### registry.json Entry

```json
{
  "id": "skill-name",
  "name": "skill-name",
  "displayName": "Human Readable Name",
  "description": "What this skill does",
  "category": "quality",
  "author": "your-github-username",
  "version": "1.0.0",
  "icon": "LucideIconName",
  "repoUrl": "https://github.com/you/your-repo",
  "skillUrl": "https://raw.githubusercontent.com/andrewkim-gif/hypercluade_market/main/skills/you/skill-name/SKILL.md",
  "downloads": 0,
  "stars": 0,
  "tags": ["tag1", "tag2"],
  "updatedAt": "2026-01-01T00:00:00Z"
}
```

### Categories

| Value | Label |
|-------|-------|
| `planning` | Planning |
| `development` | Development |
| `quality` | Quality |
| `operations` | Operations |
| `integrations` | Integrations |
| `community` | Community |

### Icons

Use any [Lucide](https://lucide.dev/icons/) icon name (PascalCase). Examples: `GitPullRequest`, `Database`, `Sparkles`, `Terminal`, `FileText`.

## Installation

Skills installed via HyperClaude Marketplace are saved to `~/.claude/commands/{name}.md`
and become available as `/{name}` slash commands in Claude Code.
