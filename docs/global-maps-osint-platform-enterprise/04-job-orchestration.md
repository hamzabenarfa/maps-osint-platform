# 04-job-orchestration.md - Job Orchestration

## 1. Why Temporal?

Managing 10,000 concurrent scraping jobs with a simple queue (RabbitMQ/BullMQ) is a nightmare purely because of **State**.
-   *Q: What if the scraper finds 500 leads and crashes on #501?*
-   *BullMQ Answer*: Fail the job. Retry from scratch. (Wasted Proxies $$).
-   *Temporal Answer*: Resume from step #501.

## 2. Workflow Structure

We define two main workflows: `DiscoveryWorkflow` and `EnrichmentWorkflow`.

### 2.1 DiscoveryWorkflow (The "Scanner")
Responsible for the recursive grid application.

1.  **Activity**: Checks ClickHouse. "Has this tile been scanned in the last 30 days?" -> If yes, Skip.
2.  **Activity**: Allocates a Scraper Slot (Rate Limiting).
3.  **Activity**: Performs the Scrape using the Strategy in Document 03.
4.  **Signal**: If saturation detected, signals `Self` (Child Workflow) to spawn 4 sub-tiles.
5.  **Output**: Stream of `PlaceID`s to a Kafka Queue (for async enrichment).

### 2.2 EnrichmentWorkflow (The "Waterfall")
Triggered by Kafka consumer.

1.  **Activity**: `CheckDatabase` (Did we already enrich this domain?).
2.  **Activity**: `ScrapeWebsite` (Custom Scraper).
    -   Timeout: 30s.
    -   RetryPolicy: 2 attempts.
3.  **Activity**: `ParseContactInfo` (Regex/NLP on HTML).
4.  **Activity (Conditional)**: `CallExternalAPI` (Hunter/etc) if high-value criteria met.
5.  **Activity**: `PersistData`.

## 3. Concurrency & Rate Limiting

We do not just "Fire and Forget". We must limit concurrency to avoid burning proxy limits or crashing the K8s cluster.

**Temporal Worker Tuning:**
-   **MaxConcurrentActivityExecutions**: 50 per Worker Node.
-   **Global Rate Limit**: Regulated by a Redis Token Bucket before entering the worker.

## 4. Handling "Zombie" Jobs

A "Zombie" is a browser that hangs (infinite loading spinner) but doesn't crash.

**Strategy:**
1.  **Activity Heartbeats**: The scraper script must ping Temporal every 10 seconds.
2.  **Timeout**: usage of `StartToCloseTimeout`.
    -   If a single URL visit takes > 45s, Temporal kills the activity.
    -   Implementation: The Wrapper around Playwright creates a `Promise.race([navigation, timeout])`.

### Code Example: Temporal Workflow

```typescript
// workflows.ts
import { proxyActivities, executeChild } from '@temporalio/workflow';
import type * as activities from './activities';

const { scrapeGridTile } = proxyActivities<typeof activities>({
  startToCloseTimeout: '2m', // Hard limit per tile
  retry: {
    initialInterval: '5s',
    maximumAttempts: 3, // Don't burn proxies on broken tiles
  },
});

export async function discoveryWorkflow(bbox: BBox, depth: number): Promise<void> {
  const result = await scrapeGridTile(bbox);
  
  if (result.saturated && depth < MAX_DEPTH) {
    const quadrants = splitBBox(bbox);
    // Parallel execution of child workflows
    await Promise.all(quadrants.map(q => 
      executeChild(discoveryWorkflow, { args: [q, depth + 1] })
    ));
  }
}
```
