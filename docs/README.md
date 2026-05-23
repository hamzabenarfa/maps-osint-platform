# Architecture & planning docs

This folder holds two architecture plans for the **Global Google Maps Scraping & OSINT Enrichment Platform**. They share the same product vision (tile-based discovery, OSINT enrichment waterfall, B2B map UI) but target different scale and infrastructure budgets.

## Which plan to use


| Plan             | Folder                                                                             | When to use                                               |
| ---------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------- |
| **Active (MVP)** | `[global-maps-osint-platform-tunisia/](global-maps-osint-platform-tunisia/)`       | Building now: Tunisia-first, single VPS, indie stack      |
| **Future scale** | `[global-maps-osint-platform-enterprise/](global-maps-osint-platform-enterprise/)` | Reference for global scale (100M+ records, K8s, Temporal) |


Start with **Tunisia**. Use **Enterprise** when you outgrow the VPS or need multi-region throughput.

## Folder layout

Both plans use the same numbered doc set (read in order):


| #   | Document                        | Tunisia-specific? | Enterprise-specific? |
| --- | ------------------------------- | ----------------- | -------------------- |
| 00  | Overview                        | Yes               | Yes                  |
| 01  | Requirements & assumptions      | Shared            | Shared               |
| 02  | High-level architecture         | Yes               | Yes                  |
| 03  | Scraping strategy & evasion     | Shared            | Shared               |
| 04  | Job orchestration               | Yes               | Yes                  |
| 05  | Data modeling                   | Shared            | Shared               |
| 06  | Storage layer                   | Yes               | Yes                  |
| 07  | Enrichment pipeline             | Shared            | Shared               |
| 08  | Backend API layer               | Yes               | Yes                  |
| 09  | Frontend map architecture       | Shared            | Shared               |
| 10  | Global scaling & infrastructure | Yes               | Yes                  |
| 11  | Security & compliance           | Yes               | Yes                  |
| 12  | Observability & ops             | Shared            | Shared               |
| 13  | Rollout & roadmap               | Yes               | Yes                  |


**Shared** = identical (or effectively the same) between both plans. **Yes** = rewritten for that edition.

## Side-by-side comparison


| Dimension             | Tunisia (MVP)                                  | Enterprise                                  |
| --------------------- | ---------------------------------------------- | ------------------------------------------- |
| **Scope**             | ~200k–500k businesses in Tunisia               | Global, 100M+ records                       |
| **Throughput target** | VPS-sized batches                              | 50k+ enriched leads/hour                    |
| **Compute**           | 1× VPS (2 vCPU / 4GB) + optional local workers | Kubernetes (GKE/EKS), spot worker pools     |
| **Orchestration**     | BullMQ on Redis                                | Temporal.io                                 |
| **API**               | Bun + ElysiaJS                                 | NestJS + API gateway (Kong/Nginx)           |
| **Database**          | PostgreSQL 16 + PostGIS                        | Postgres (ops) + ClickHouse (geo/analytics) |
| **Streaming / lake**  | —                                              | Kafka/Redpanda + MinIO/S3                   |
| **Object storage**    | Cloudflare R2                                  | MinIO/S3                                    |
| **Frontend**          | Vite + React on Cloudflare Pages               | Next.js + Mapbox                            |
| **Scraping workers**  | Hybrid: VPS (limited) + home machine via Redis | K8s Playwright fleet                        |
| **Networking**        | Cloudflare Tunnel, R2, Access                  | Standard cloud region deployment            |
| **Deploy**            | Docker Compose on one host                     | Multi-pool K8s (system + scraper nodes)     |


## Doc index

### Tunisia — active plan

- [00-overview](global-maps-osint-platform-tunisia/00-overview.md)
- [01-requirements-and-assumptions](global-maps-osint-platform-tunisia/01-requirements-and-assumptions.md)
- [02-high-level-architecture](global-maps-osint-platform-tunisia/02-high-level-architecture.md)
- [03-scraping-strategy-and-evasion](global-maps-osint-platform-tunisia/03-scraping-strategy-and-evasion.md)
- [04-job-orchestration](global-maps-osint-platform-tunisia/04-job-orchestration.md)
- [05-data-modeling](global-maps-osint-platform-tunisia/05-data-modeling.md)
- [06-storage-layer](global-maps-osint-platform-tunisia/06-storage-layer.md)
- [07-enrichment-pipeline](global-maps-osint-platform-tunisia/07-enrichment-pipeline.md)
- [08-backend-api-layer](global-maps-osint-platform-tunisia/08-backend-api-layer.md)
- [09-frontend-map-architecture](global-maps-osint-platform-tunisia/09-frontend-map-architecture.md)
- [10-global-scaling-infrastructure](global-maps-osint-platform-tunisia/10-global-scaling-infrastructure.md)
- [11-security-and-compliance](global-maps-osint-platform-tunisia/11-security-and-compliance.md)
- [12-observability-and-ops](global-maps-osint-platform-tunisia/12-observability-and-ops.md)
- [13-rollout-and-roadmap](global-maps-osint-platform-tunisia/13-rollout-and-roadmap.md)

### Enterprise — scale reference

- [00-overview](global-maps-osint-platform-enterprise/00-overview.md)
- [01-requirements-and-assumptions](global-maps-osint-platform-enterprise/01-requirements-and-assumptions.md)
- [02-high-level-architecture](global-maps-osint-platform-enterprise/02-high-level-architecture.md)
- [03-scraping-strategy-and-evasion](global-maps-osint-platform-enterprise/03-scraping-strategy-and-evasion.md)
- [04-job-orchestration](global-maps-osint-platform-enterprise/04-job-orchestration.md)
- [05-data-modeling](global-maps-osint-platform-enterprise/05-data-modeling.md)
- [06-storage-layer](global-maps-osint-platform-enterprise/06-storage-layer.md)
- [07-enrichment-pipeline](global-maps-osint-platform-enterprise/07-enrichment-pipeline.md)
- [08-backend-api-layer](global-maps-osint-platform-enterprise/08-backend-api-layer.md)
- [09-frontend-map-architecture](global-maps-osint-platform-enterprise/09-frontend-map-architecture.md)
- [10-global-scaling-infrastructure](global-maps-osint-platform-enterprise/10-global-scaling-infrastructure.md)
- [11-security-and-compliance](global-maps-osint-platform-enterprise/11-security-and-compliance.md)
- [12-observability-and-ops](global-maps-osint-platform-enterprise/12-observability-and-ops.md)
- [13-rollout-and-roadmap](global-maps-osint-platform-enterprise/13-rollout-and-roadmap.md)

