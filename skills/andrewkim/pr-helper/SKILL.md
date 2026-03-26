---
name: pr-helper
version: 1.0.0
description: "Auto-generate PR title, description, and checklist from git diff"
author: andrewkim
tags: [git, pr, github, automation]
---

# /pr-helper

Analyzes your current branch diff and generates a complete, well-formatted pull request description.

## Usage
```
/pr-helper [base branch? default: main]
```

## What It Does

1. Runs `git log <base>...HEAD` to collect all commits on this branch
2. Runs `git diff <base>...HEAD` to analyze all changes
3. Generates a structured PR description ready to paste into GitHub/GitLab

## Output Format

```markdown
## PR Title
[type(scope): concise description — under 72 chars]

## Summary
- [bullet: what changed and why]
- [bullet: ...]

## Changes
| File | Type | Description |
|------|------|-------------|
| path/to/file | feat/fix/refactor | What changed |

## Test Plan
- [ ] Unit tests pass
- [ ] [feature-specific test step]
- [ ] [feature-specific test step]

## Screenshots (if UI change)
[prompt: add before/after screenshots here]

## Checklist
- [ ] Self-reviewed the diff
- [ ] No console.log or debug code left
- [ ] Updated docs/comments if needed
- [ ] Breaking changes documented
```

## Protocol

```
1. Detect base branch (default: main, fallback: master)
2. git log --oneline <base>..HEAD
3. git diff --stat <base>..HEAD
4. Categorize changes: feat / fix / refactor / chore / docs / test
5. Draft title using Conventional Commits format
6. Generate body with summary, changes table, test plan
7. Output ready-to-paste markdown
```
