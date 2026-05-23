# 04-job-orchestration.md - Job Orchestration (BullMQ)

## 1. Why BullMQ (over Temporal)?

For a single-VPS setup, **Temporal** is heavy infrastructure (requires its own DB, Elastic, Frontend, 4+ services).
**BullMQ** is a Node/Bun library that runs on Redis. It provides:
-   Retries
-   Delayed Jobs
-   Priorities (High priority for "Tunis center", low for "Desert")
-   Concurrency Control

It fits perfectly in our 4GB RAM constraint.

## 2. Workflow Structure

We replace "Workflows" with "Queue Chains".

### 2.1 The Queues
1.  `discovery-queue`: Grid search tasks.
    -   Processor: Navigates G-Maps, scrolls, extracts Place IDs.
    -   On Success: Adds Place IDs to `enrichment-queue`.
2.  `enrichment-queue`: Visiting websites.
    -   Processor: Visits `website_url`, extracts emails.

### 2.2 Concurrency Strategy
-   **VPS Worker**: Limit concurrency to **2**.
    -   `new Worker('discovery', processor, { concurrency: 2 })`
-   **Local Worker**: Limit concurrency to **10+** (depending on your local machine).
    -   Using the exact same code, just connected to the remote Redis.

## 3. Handling "Zombie" Jobs
Playwright hangs.
**Strategy covers**:
1.  **Job Timeout**: `opts.timeout: 45000` (45s). If the worker doesn't finish, BullMQ kills it.
2.  **Sandboxing**: In Bun/Node, we run the processor in a separate thread/process. If it hangs, we can `process.kill()` it without killing the main API.

### Code Example: BullMQ with Bun

```typescript
// worker.ts
import { Worker } from 'bullmq';
import { scrapeGrid } from './scraper';

const redisConnection = { host: 'vps-ip', port: 6379, password: '...' };

const worker = new Worker('discovery-queue', async job => {
  console.log(`Processing tile ${job.data.tileId}`);
  
  // 45s hard timeout inside the scraper logic
  const results = await scrapeGrid(job.data.bbox, { timeout: 45000 });
  
  return results;
}, { 
  connection: redisConnection,
  concurrency: process.env.IS_VPS ? 2 : 10 // Dynamic concurrency
});
```

## 4. Rate Limiting (Tunisia Context)
Google Maps Tunisia is less aggressive than US/EU, but we still need care.
-   **BullMQ RateLimit**:
    ```typescript
    {
       limiter: {
         max: 10,
         duration: 1000 // Max 10 jobs per second globally
       }
    }
    ```
