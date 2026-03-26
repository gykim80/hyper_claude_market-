---
name: commit-helper
version: 1.0.0
description: "Generate Conventional Commits messages from staged changes"
author: andrewkim
tags: [git, commit, conventional-commits]
---

# /commit-helper

Reads your staged changes and writes a Conventional Commits-compliant commit message.

## Usage
```
/commit-helper
```

## Conventional Commits Format
```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

**Types:** `feat` | `fix` | `refactor` | `chore` | `docs` | `test` | `perf` | `style` | `ci`

## Protocol

```
Step 1: Run `git diff --cached --stat` — list staged files
Step 2: Run `git diff --cached` — read full diff
Step 3: Determine:
  - type: what kind of change (feat/fix/refactor/etc.)
  - scope: which module/component was changed
  - subject: one-line imperative description (≤72 chars, no period)
  - body: if change is complex, explain WHY not WHAT
  - breaking: detect breaking changes → add BREAKING CHANGE footer
Step 4: Output the commit message
Step 5: Ask: "Run git commit with this message? (y/n)"
```

## Examples

```
feat(auth): add OAuth2 Google login flow

Implements Google OAuth2 using passport.js.
Adds /auth/google and /auth/google/callback routes.
Session persisted via express-session + Redis.
```

```
fix(api): handle null user in /profile endpoint

Caused 500 errors for unverified accounts.
Now returns 401 with a clear message.
```

## Iron Law
**Never include "what was done" in body — only "why it was done".**
