# 02-high-level-architecture.md - Component Architecture (VPS Edition)

## 1. Physical Architecture: The "Hybrid" Model

We are constrained by 4GB RAM. A Headless Browser takes ~200MB-1GB RAM. Running 10 browsers + Database + API on the VPS will crash it (OOM Killer).

**The Solution: Split Control and Compute.**

### The VPS (Control Plane)
-   **Role**: The "Brain".
-   **Services**:
    -   Postgres (Data).
    -   Redis (Job Queue).
    -   Bun/Elysia (API).
    -   Cloudflare Tunnel (`cloudflared`).
-   **Resource Budget**:
    -   Postgres: 1GB (tuned shared_buffers).
    -   Redis: 256MB.
    -   Bun API: 256MB.
    -   System/Overhead: 512MB.
    -   **Remaining for Scrapers**: ~2GB (Allows ~2-4 concurrent browsers safely).

### The Local Worker (Compute Plane)
-   **Role**: The "Muscle".
-   **Machine**: Your local Dev machine (or cheap temporary laptops/desktops).
-   **Mechanism**: A simple Bun script that connects to the VPS Redis (via secured Tunnel or Public IP), pops a job, scrapes Google, and sends JSON back.
-   **Benefit**: You get the power of your local CPU/RAM for free. 4GB VPS becomes just a coordinator.

## 2. Serverless vs. Containers vs. Bun

**Decision: Docker Compose with Bun.**

### Why Bun?
-   **Startup**: Instant.
-   **Tests**: Built-in test runner is 10x faster than Jest.
-   **Memory**: Typically uses 30-50% less RAM than Node.js for simple HTTP servers, giving us more room for the database.

## 3. Technology Stack Choice (Indie/Tunisia Profile)

| Component | Choice | Justification |
| :--- | :--- | :--- |
| **Backend** | **Bun + ElysiaJS** | Maximum performance per MB of RAM. |
| **Scraper** | **Playwright (Bun)** | Run mainly on Local Machine, acting as a worker node. |
| **Workflow** | **BullMQ** | Simple, robust, runs on Redis. Temporal is too heavy for 4GB RAM. |
| **Database** | **Postgres (PostGIS)** | Single node. Sufficient for Tunisia's <1M businesses. |
| **Frontend** | **Vite (React)** | Statically generated, hosted on CF Pages (Free). |
| **Storage** | **Cloudflare R2** | Cheaper than AWS S3. Zero egress fees. |
| **Access** | **Cloudflare Tunnel** | Expose VPS without opening ports. Free SSL. |

## 4. Scalability Path
If we succeed in Tunisia and want to go Global:
1.  **Upgrade DB**: Move Postgres to a managed provider or larger VPS; migrate analytics to ClickHouse.
2.  **Move Workers**: Deploy the "Local Worker" container to a fleet of Spot Instances (AWS/Hetzner).
3.  **Upgrade Queue**: Migrate BullMQ to Temporal if workflows become 10+ steps complex.
