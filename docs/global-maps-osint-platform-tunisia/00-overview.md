# 00-overview.md - Executive Summary (Tunisia / Indie Stack Edition)

## Executive Summary

The **Global Google Maps Scraping & OSINT Enrichment Platform** is redesigned here as a lean, high-performance system optimized for:
1.  **Tunisia-First**: Specifically targeting the ~200k-500k businesses in Tunisia initially.
2.  **Extreme Efficiency**: Running on a single 2 vCPU / 4GB RAM VPS.
3.  **Speed**: Leveraging **Bun** and **ElysiaJS** for maximum throughput with minimal CPU overhead.
4.  **Hybrid Connectivity**: Utilizing **Cloudflare Tunnels** to securely expose limited resources and **Local Workers** (your home machine) to offload heavy browser scraping tasks.

### Top-Level Structural Diagram

```mermaid
graph TD
    User[B2B User]

    %% Entry points
    User -->|HTTPS| PAGES[Cloudflare Pages Frontend]
    User -->|Cloudflare Tunnel| VPS[VPS 4GB RAM 2 vCPU]

    %% VPS Core
    subgraph VPS_ENV[VPS Control Plane and API]
        VPS --> ELYSIA[ElysiaJS API Bun]
        ELYSIA -->|Queue Jobs| REDIS[Redis BullMQ]
        ELYSIA -->|Read Write| PG[(Postgres PostGIS)]
    end

    %% Cloudflare Edge
    subgraph EDGE[Cloudflare Edge]
        R2[(Cloudflare R2 Storage)]
    end

    PAGES -->|API Calls| ELYSIA
    ELYSIA -->|Store Images| R2

    %% Scraping Workers
    subgraph WORKERS[Scraping Workers Hybrid]
        LOCAL[Local Machine]
        VPS_WORKER[VPS Scraper Limited Concurrency]
    end

    REDIS -->|Job| LOCAL
    REDIS -->|Job| VPS_WORKER

    LOCAL -->|Proxied Traffic| GOOGLE[Google Maps]
    VPS_WORKER -->|Proxied Traffic| GOOGLE

    LOCAL -->|Save Results| PG
    VPS_WORKER -->|Save Results| PG

```

## Key Differentiators

1.  **Bun + ElysiaJS**: Chosen for sub-millisecond startup and lower memory footprint compared to Node/NestJS.
2.  **Hybrid Scraping**: Heavy rendering (Chrome/Playwright) is RAM hungry. 4GB RAM is tight for a fleet. We allow **Remote Workers** (e.g., your local Dev machine) to connect to the VPS Redis, pick up jobs, scrape, and push results back. This allows you to scale scraping power without upgrading the VPS.
3.  **Cloudflare Native**: Uses R2 (Zero egress fees) for storage and Cloudflare Access for security (no VPN needed).

## Tech Stack Summary

-   **Runtime**: **Bun** (JavaScript/TypeScript).
-   **Framework**: **ElysiaJS** (Fastest Node-compatible framework).
-   **Queue**: **BullMQ** (Redis-based, lighter than Temporal).
-   **Database**: **PostgreSQL 16** (with PostGIS).
-   **Storage**: **Cloudflare R2** (S3 Compatible).
-   **Frontend**: **Vite + React** (Deployed to Cloudflare Pages).
-   **Orchestration**: Docker Compose (Single Host).
