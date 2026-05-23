# 13-rollout-and-roadmap.md - Rollout Plan (Tunisia MVP)

## Phase 1: The Tunisia MVP (Weeks 1-3)
**Goal**: Scrape Tunis & Sfax (~10k leads), Single VPS.
-   [ ] **Infra**: Provision 4GB VPS. Install Docker & Bun.
-   [ ] **Connectivity**: Setup Cloudflare Tunnel & R2 Buckets.
-   [ ] **Scraper**: Implement Grid Search (Tunis Center Coordinates).
-   [ ] **Execution**: Run Scrapers *Locally* pointing to VPS Redis.
-   [ ] **Output**: Raw CSV export from Postgres.

## Phase 2: The Platform (Weeks 4-6)
**Goal**: Automated Weekly Scans, UI for Filtering.
-   [ ] **Backend**: Deploy ElysiaJS API to VPS.
-   [ ] **Frontend**: Deploy Vite App to Cloudflare Pages.
-   [ ] **Data**: "Tunisia Business Index" (Cleaned/Deduplicated in Postgres).
-   [ ] **Workflow**: Scheduled BullMQ Jobs (Cron).

## Phase 3: Expansion (Month 2+)
**Goal**: Full Country Coverage + Neighboring Markets (Algeria/Morocco).
-   [ ] **Proxies**: Optimize rotation for North African latency.
-   [ ] **Workers**: Add 2nd VPS or Spot Instances if local machine is insufficient.
-   [ ] **Enrichment**: Add "Local Waterfall" (check `.tn` registries).

## Risk Register (Tunisia Specific)
1.  **Payment Restrictions**: Paying for US Proxies/APIs from Tunisia can be hard (Hard currency limits).
    *   *Mitigation*: Use Crypto or local resellers if available; Use free tier heavy architecture.
2.  **Latency**: VPS in Europe (France/Italy) is best for Tunisia. Don't host in US-East.
    *   *Recommendation*: Hetzner (Germany) or OVH (France).
