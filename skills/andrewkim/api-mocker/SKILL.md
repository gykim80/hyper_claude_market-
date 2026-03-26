---
name: api-mocker
version: 1.0.0
description: "Generate mock server code and test fixtures from OpenAPI spec or example requests"
author: andrewkim
tags: [api, mock, testing, openapi]
---

# /api-mocker

Takes an API spec or example request/response and generates a fully working mock server + test fixtures.

## Usage
```
/api-mocker [OpenAPI YAML/JSON path, or paste example curl/request]
```

## Output Options

- **MSW (Mock Service Worker)** — for frontend React/Vue apps
- **Express mock server** — standalone Node.js mock
- **Vitest/Jest fixtures** — static JSON fixtures for unit tests
- **Playwright mocks** — `page.route()` intercept handlers

## Protocol

```
Step 1: Parse input — detect format (OpenAPI 3.x / Swagger 2 / curl / raw JSON)
Step 2: Extract endpoints:
  - method, path, query params, request body schema, response schema
Step 3: Generate realistic mock data (Faker.js patterns, not Lorem Ipsum)
Step 4: Choose output format based on project context:
  - package.json has "msw" → MSW handlers
  - package.json has "express" → Express mock server
  - No package.json → ask user
Step 5: Output files with usage instructions
```

## Output Example (MSW)

```typescript
// mocks/handlers.ts
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/users/:id", ({ params }) => {
    return HttpResponse.json({
      id: params.id,
      name: "Jane Doe",
      email: "jane@example.com",
      createdAt: "2026-01-15T09:00:00Z",
    });
  }),

  http.post("/api/users", async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: "usr_abc123", ...body }, { status: 201 });
  }),
];
```

## Iron Law
**Mock data must be realistic — use domain-appropriate values, not "string" or 123.**
