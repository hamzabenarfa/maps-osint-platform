# 02-high-level-architecture.md - Component Architecture

## 1. Component Diagram

The system follows a **Worker-Queue-Result** pattern, heavily relying on **Temporal** to manage the complexity of multi-step scraping workflows.

### Core Components

1.  **The API Gateway (NestJS)**:
    -   Handles JWT Auth, Rate Limiting, and Request Validation.
    -   Translates User Intent ("Scrape Berlin") into Workflow Signals.

2.  **The Orchestrator (Temporal)**:
    -   **Why Temporal?** Scraping is flaky. Proxies fail. Browsers crash. Temporal guarantees that if a scrape fails at step 3 of 5, it retries step 3, rather than restarting the whole job.
    -   Manages the "Saga": Discover -> Details -> Enrich -> Store.

3.  **The Scraper Fleet (K8s + Playwright)**:
    -   Stateless pods running Headless Chromium.
    -   Managed by a Horizontal Pod Autoscaler (HPA) based on Queue Depth.

4.  **The Data Warehouse (ClickHouse)**:
    -   Stores the "Golden Record".
    -   Optimized for broad analytical queries ("Group by City") and Geospatial filtering.

5.  **The Search Index (Meilisearch - Optional)**:
    -   For "Fuzzy Search" of business names if ClickHouse keyword search proves insufficient (Optimization phase).

## 2. Serverless vs. Containers: The Verdict

**Decision: We will use Containers (Kubernetes) on Spot Instances.**

### Why NOT Serverless (AWS Lambda / Vercel Functions)?
1.  **Runtime Limits**: Google Maps often requires complex interaction (scrolling, clicking "Load More"). A session can last 2-5 minutes. Lambda's 15-minute limit is fine, but the *cost* per GB-second for running a headless browser (which needs ~2GB RAM) is astronomical compared to EC2.
2.  **IP Reputation**: Serverless IP ranges (AWS Lambda) are heavily flagged. You CANNOT scrape Google Maps from a datacenter IP without immediate CAPTCHAs. You MUST route through proxies.
3.  **Cold Starts**: Booting Chromium takes 1-3 seconds. In Lambda, you pay this penalty on every invocation. In K8s, we keep browsers "warm" in long-running pods.

### The Container Economics (Spot Instances)
-   **Instance**: `c6g.xlarge` (ARM-based Graviton, cheaper).
-   **Throughput**: A single `2 vCPU / 4GB RAM` pod can handle ~5 concurrent browser contexts (tabs).
-   **Cost**: Spot instances are ~70-90% cheaper than On-Demand. Since our scrapers are stateless (Temporal handles retries), if a Spot node is killed, we lose nothing but a few seconds of work.

## 3. Technology Stack Choice

| Component | Choice | Justification |
| :--- | :--- | :--- |
| **Backend** | **Node.js (TypeScript)** | Unified language with frontend. Excellent async I/O for 1000s of network requests. |
| **Scraper** | **Playwright + Stealth** | Better than Puppeteer for modern evasion. Native TypeScript support. |
| **Workflow** | **Temporal** | "Code as Infrastructure". Handles retries, timeouts, and cron schedules natively. |
| **Database** | **Postgres + ClickHouse** | Postgres for relations (Users/Teams), ClickHouse for the 100M+ Rows. |
| **Frontend** | **React + Mapbox GL** | Mapbox is superior to Leaflet for vector tile rendering (vital for 50k+ points). |
| **Infra** | **Terraform** | IaaC is mandatory for a system with this many moving parts. |
