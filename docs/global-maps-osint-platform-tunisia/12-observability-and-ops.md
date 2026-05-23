# 12-observability-and-ops.md - Observability & Ops

## 1. The Metric That Matters: "Extraction Yield"
Server CPU/RAM metrics are useless for scraping.
The only metric that matters is **Yield**.

-   **Formula**: `Yield = (Leads Extracted) / (Search Tiles Scanned)`
-   **Baseline**: Established historically (e.g., "Berlin Restaurants typically yields 15 per tile").
-   **Alert**: If `Yield` drops by 30% deviation, **Google Changed the DOM**.
-   **Response**: Pause all jobs. Wake up the Engineer.

## 2. Logging Strategy
We generate massive log volume.
**Do not** log full HTML.
**Do** log:
-   `JobId`
-   `ProxyIP` (to detect bad providers)
-   `ResponseCode`
-   `ExtractionCount`
-   `EnrichmentStatus`

**Stack**:
-   **Loki**: For grep-able logs (cheaper than Elastic).
-   **Grafana**: Visualization.

## 3. Proxy Monitoring
We must monitor Proxy Performance strictly.
-   **Metric**: `Proxy_403_Rate` per Provider.
-   **Action**: If BrightData > 5% failure, auto-switch to Smartproxy via dynamic config.

## 4. CI/CD Pipeline
-   **Selector Tests**:
    -   Every 6 hours, a GitHub Action runs a "Canary Scrape" against `google.com/maps/search/starbucks`.
    -   If it fails to find "Starbucks", the pipeline fails and prevents any new deployments.

```yaml
# .github/workflows/canary-scrape.yml
name: Canary Scrape
on: 
  schedule:
    - cron: '0 */6 * * *'
jobs:
  validate-selectors:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm install && npm run test:canary
```
