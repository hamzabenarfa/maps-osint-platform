# 08-backend-api-layer.md - API Layer Architecture

## 1. Framework Choice: NestJS

We choose **NestJS** over Express/Fastify for its:
-   **Strict Architecture**: Controllers, Services, Modules. Essential for a team.
-   **TypeScript First**: Shared types with the Scraper and Frontend.
-   **Dependency Injection**: Makes testing services (like the BillingService or JobService) easy.

## 2. API Boundaries

### Public API (Client Facing)
-   Auth: Bearer Token (JWT from Supabase/Clerk).
-   Rate Limit: 60 req/min for free tier.

**Endpoints:**
-   `POST /v1/jobs`: Submit a new search job (Async). Returns `job_id`.
-   `GET /v1/jobs/{id}`: Poll status.
-   `GET /v1/businesses`: The "Search" endpoint.
    -   Query Params: `bbox=12,13,14,15`, `filters={rating: {gt: 4}}`.
    -   Backend: Translates this directly into a **ClickHouse SQL Query**.

### Internal API (Worker Facing)
-   Auth: mTLS or Private Network Only.
-   Purpose: Scrapers reporting back health, or getting configuration configs.

## 3. Rate Limiting & Throttling
We implement a **Global Redis Rate Limiter**.
We do not want a single user to crash our ClickHouse cluster with complex aggregations.

```typescript
// app.module.ts
import { ThrottlerModule } from '@nestjs/throttler';

@Module({
  imports: [
    ThrottlerModule.forRoot({
      ttl: 60,
      limit: 100, // 100 requests per minute
    }),
  ],
})
export class AppModule {}
```

## 4. Authentication Strategy
We delegate Identity Management to **Supabase Auth** or **Clerk**.
-   **Why?** We don't want to maintain password hashes, reset flows, or 2FA.
-   **Integration**: The Access Token is passed in headers. We use a `Passport` strategy to validate the JWT signature using the provider's Public Key.

## 5. Handling Long-Running Exports
Users will want to "Export CSV" of 50k rows.
-   **Bad**: Streaming 50k rows through the API Response (Timeouts!).
-   **Good**: API triggers a `GenerateCsvWorkflow` in Temporal.
    -   Worker generates file, uploads to S3 (Signed URL).
    -   User gets a notification/email with the download link.
