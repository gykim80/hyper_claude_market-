---
name: sql-optimizer
version: 1.0.0
description: "Analyze slow SQL queries and suggest indexes, rewrites, and execution plan improvements"
author: andrewkim
tags: [sql, database, performance, optimization]
---

# /sql-optimizer

Analyzes SQL queries for performance issues and provides actionable optimization recommendations.

## Usage
```
/sql-optimizer [paste SQL query or file path]
```

## What It Analyzes

1. **Query Structure** — SELECT *, unnecessary JOINs, subquery vs CTE tradeoffs
2. **Index Opportunities** — Missing indexes on WHERE/JOIN/ORDER BY columns
3. **N+1 Detection** — Patterns that suggest ORM N+1 anti-patterns
4. **Execution Plan** — EXPLAIN plan interpretation and bottleneck identification
5. **Pagination** — OFFSET performance on large tables → keyset pagination suggestion

## Protocol

```
Step 1: Parse the SQL query
Step 2: Identify the database (PostgreSQL / MySQL / SQLite — infer from syntax)
Step 3: Analyze each clause:
  - FROM / JOIN: index coverage, join order
  - WHERE: sargability, index use
  - ORDER BY / GROUP BY: sort cost
  - SELECT: unnecessary columns, *
Step 4: Generate optimized query
Step 5: List recommended indexes with CREATE INDEX statements
Step 6: Estimate improvement (qualitative: low/medium/high impact)
```

## Output Format

```markdown
## SQL Optimization Report

### Original Query
[original SQL]

### Issues Found
- 🔴 [issue]: description
- 🟡 [issue]: description

### Optimized Query
[rewritten SQL]

### Recommended Indexes
\`\`\`sql
CREATE INDEX idx_... ON table(column);
\`\`\`

### Expected Impact
[Low / Medium / High] — reason
```

## Iron Law
**Always explain WHY the optimization works, not just what to change.**
