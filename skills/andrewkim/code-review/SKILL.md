---
name: code-review
version: 1.0.0
description: "Deep code review — bugs, security, performance, style analysis"
author: andrewkim
tags: [review, quality, pr, git]
---

# /code-review

Performs a thorough code review on the current diff or specified files.

## Usage
```
/code-review [file or PR diff]
```

## What It Does

1. **Bug Detection** — Logic errors, off-by-one issues, null dereferences, unhandled edge cases
2. **Security Scan** — OWASP Top 10, injection risks, exposed secrets, auth flaws
3. **Performance** — N+1 queries, unnecessary re-renders, missing memoization, inefficient loops
4. **Code Style** — Naming conventions, dead code, overly complex logic, missing error handling
5. **Test Coverage** — Identify untested paths, suggest test cases

## Review Protocol

```
Step 1: Run `git diff HEAD` or read specified files
Step 2: Analyze each change with severity tagging:
  - 🔴 CRITICAL — must fix before merge
  - 🟡 WARNING  — should fix, explain why
  - 🔵 SUGGEST  — optional improvement
Step 3: Output structured report
Step 4: Provide a final merge recommendation
```

## Output Format

```markdown
## Code Review Report

### Summary
[1-2 sentence overall assessment]

### Issues Found

#### 🔴 Critical
- [file:line] Description + fix suggestion

#### 🟡 Warnings
- [file:line] Description + fix suggestion

#### 🔵 Suggestions
- [file:line] Description

### Merge Recommendation
[ ] ✅ Approve   [ ] ⚠️ Approve with fixes   [ ] ❌ Request changes
```

## Iron Law
**Never approve code with unhandled security issues or critical bugs.**
