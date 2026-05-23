# 13-rollout-and-roadmap.md - Rollout Plan

## Phase 1: The MVP (Weeks 1-4)
**Goal**: Scrape 1 City, No User Accounts.
-   [ ] Infrastructure: Deploy K8s Cluster (1 node).
-   [ ] Scraper: Implement Grid Search & Basic Playwright.
-   [ ] Storage: PostgreSQL only (No ClickHouse yet).
-   [ ] Output: CSV File directly on S3.

## Phase 2: The Platform (Weeks 5-8)
**Goal**: Multi-User, Enrichment, UI.
-   [ ] Frontend: Next.js + Mapbox UI implementation.
-   [ ] Database: Migrate Search to ClickHouse.
-   [ ] Pipeline: Connect Temporal Workflow for Enrichment Waterfall.
-   [ ] Leads: Reach 1M records (Target: New York, London, Berlin).

## Phase 3: Scale & Optimization (Weeks 9-12)
**Goal**: 50M Records, positive unit economics.
-   [ ] Infra: Enable Spot Instances & Autoscaling.
-   [ ] Proxies: Optimize rotation logic to reduce cost.
-   [ ] Feature: "API Access" for customers.

## Phase 4: Intelligence (Week 12+)
**Goal**: V2.0 Features.
-   [ ] **Change Detection**: Re-scrape old records to see if they closed.
-   [ ] **Brand Monitoring**: "Show me all new Burger places that opened this week."
-   [ ] **Employee Growth**: Track LinkedIn headcount over time.

## Risk Register
1.  **Google Lawsuit**: High risk. Mitigation: LLC liability shield, operate in favorable jurisdiction.
2.  **Proxy Costs**: Medium risk. Mitigation: Aggressive caching and code optimization.
3.  **Data Staleness**: Medium risk. Mitigation: "Last Scraped" decay logic in search ranking.
