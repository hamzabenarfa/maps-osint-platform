# 00-overview.md - Executive Summary

## Executive Summary

The **Global Google Maps Scraping & OSINT Enrichment Platform** is a high-throughput, distributed intelligence system designed to discover, extract, and enrich business data at a global scale. 

Unlike generic scrapers, this platform focuses on **geospatial precision** and **cost-efficient enrichment**. It treats a "Coordinate Tile" as the fundamental unit of work, allowing for systematic scanning of entire cities or countries. It leverages a "Waterfall" enrichment strategy to minimize the usage of expensive third-party data providers, prioritizing free/open-source intelligence (OSINT) first.

The system is architected to handle **100M+ active business records** and sustain a throughput of **50k+ enriched leads per hour**, serving this data via a high-performance Mapbox-based interface.

### Top-Level Structural Diagram

```mermaid
graph TD
    User[B2B User] -->|Queries & Jobs| FE[Frontend - Next.js/Mapbox]
    FE -->|API Requests| API[API Gateway - Kong/Nginx]
    
    subgraph "Control Plane"
        API -->|Submit Job| W_API[Workflow API - Node.js]
        W_API -->|Trigger| TEMP[Temporal Orchestrator]
        TEMP -->|Manage State| DB_OPS[(Postgres - Ops DB)]
    end

    subgraph "Extraction Plane (K8s)"
        TEMP -->|Dispatch Task| WORKER[Node.js Workers]
        WORKER -->|Spawns| PW[Playwright Scrapers]
        PW -->|Route Traffic| PROXY[Smart Proxy Rotator]
        PROXY -->|HTTP/TLS| GMAPS[Google Maps / Websites]
    end

    subgraph "Enrichment Plane"
        WORKER -->|Enrich| EF[Enrichment Function]
        EF -->|1. Scrape Site| SITE[Company Website]
        EF -->|2. DNS/MX| DNS[DNS Utilities]
        EF -->|3. Paid API| VENDOR[Clearbit/Hunter/Etc]
    end

    subgraph "Data Plane"
        WORKER -->|Raw HTML/JSON| S3[(MinIO/S3 - Data Lake)]
        WORKER -->|Structured Data| KAFKA[Redpanda/Kafka]
        KAFKA -->|Ingest| CLICK[(ClickHouse - Analytics/Geo)]
    end

    API -->|Read Data| CLICK
```

## Key Differentiators

1.  **Tile-Based Discovery**: We do not rely solely on keywords. We implement a Quadkey/S2 grid system to scan areas systematically.
2.  **Enrichment Waterfall**: We aggressively avoid $0.10/record API calls. We scrape the company website for `mailto:` links, check `security.txt`, and parse social links before paying a vendor.
3.  **Hybrid Storage**: Postgres for transactional job state (acid compliance), ClickHouse for reading/filtering 100M+ geospatial points in milliseconds.

## Tech Stack Summary

-   **Language**: TypeScript (Node.js) used for both Backend and Scrapers (sharing types).
-   **Orchestration**: Temporal.io (handling long-running workflows with retries).
-   **Compute**: Kubernetes (GKE/EKS) on Spot Instances.
-   **Data**: Postgres (Ops), ClickHouse (Analytics/Geo), MinIO/S3 (Raw Artifacts).
-   **Frontend**: Next.js + React Map GL (Mapbox Vector Tiles).
