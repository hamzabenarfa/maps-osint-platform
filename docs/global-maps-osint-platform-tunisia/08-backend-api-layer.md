# 08-backend-api-layer.md - API Layer (ElysiaJS + Bun)

## 1. Framework Choice: ElysiaJS

**ElysiaJS** is critical for this architecture.
-   **Performance**: Near C++ speeds for HTTP routing.
-   **Type Safety**: End-to-end type safety (Eden Treaty) sharing types with the Frontend *without* a build step.
-   **Swagger**: Auto-generated documentation at `/swagger`.

## 2. API Structure

```typescript
// src/index.ts
import { Elysia, t } from 'elysia';
import { swagger } from '@elysiajs/swagger';
import { jobsController } from './controllers/jobs';

const app = new Elysia()
  .use(swagger())
  .group('/v1', app => app
    .use(jobsController)
    // ... other modules
  )
  .listen(3000);
```

## 3. Worker Communication
The API does NOT scrape.
It pushes to Redis (BullMQ).

-   `POST /v1/search`:
    1.  Validate Body (Zod/TypeBox).
    2.  Calculate Tiles (GeoJSON).
    3.  Push `discovery` jobs to Redis.
    4.  Return `202 Accepted { jobId: ... }`.

## 4. Authentication
Use **Supabase Auth** (Free Tier is generous) or a simple API Key table in Postgres if you want zero dependencies.
Given "Tunisia/MVP", **Simple API Key** middleware is often enough for B2B.

```typescript
.derive(({ headers }) => {
    const auth = headers['authorization']
    return {
        user: validateToken(auth)
    }
})
```

## 5. Deployment
-   **Process Manager**: Docker or `pm2` (installed via `bun install -g pm2`).
-   **Reverse Proxy**: **Nginx** is NOT strictly needed if using Cloudflare Tunnel, but good for local header management. We'll use Cloudflare Tunnel directly to the Elysia port.
