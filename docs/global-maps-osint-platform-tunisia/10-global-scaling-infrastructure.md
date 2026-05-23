# 10-global-scaling-infrastructure.md - Infrastructure (VPS & Cloudflare)

## 1. Single Node Deployment

We do not use Kubernetes (too much RAM overhead).
We use **Docker Compose**.

### `docker-compose.yml`
```yaml
version: '3.8'
services:
  # The Brain
  api:
    build: .
    ports: ["3000:3000"]
    environment:
      - DATABASE_URL=postgres://...
      - REDIS_URL=redis://...
    depends_on: [postgres, redis]

  # The Local Scraper (VPS capacity)
  # Only run 2 to save RAM. Connects to the same Redis.
  scraper-worker:
    build: ./scraper
    environment:
      - CONCURRENCY=2
      - REDIS_URL=redis://redis:6379 
    deploy:
      resources:
        limits:
          memory: 1.5G

  # Infrastructure
  postgres:
    image: postgis/postgis:16-3.4
    volumes: [pgdata:/var/lib/postgresql/data]
    shm_size: 1g # Important for shared_buffers

  redis:
    image: valkey/valkey:7.2 # Performant Redis fork
    
  # Exposure
  cloudflared:
    image: cloudflare/cloudflared
    command: tunnel run
    environment:
      - TUNNEL_TOKEN=${CF_TOKEN}
```

## 2. Cloudflare Strategy (The "poor man's AWS")

1.  **Cloudflare Tunnel**:
    -   Exposes `localhost:3000` -> `api.yourdomain.com`.
    -   Secure, DDoS protected, no open firewall ports.
2.  **Cloudflare R2**:
    -   Replaces S3. Used for backups and CSV exports.
3.  **Cloudflare Pages**:
    -   Deploys `frontend/dist`.
    -   `git push` -> Auto deploy.

## 3. Scaling "Out" (Zero Cost)
When you need more scrape power:
1.  Open your local Laptop/PC.
2.  Run `bun run worker.ts`.
3.  Set `REDIS_URL` `redis://:password@vps-ip:6379`.
    *   *Note: You need to expose Redis port via Tunnel or Wireguard for security, or just SSH Tunnel.*
    *   `ssh -L 6379:localhost:6379 user@vps`
    *   Then local worker connects to `localhost:6379`.
4.  Your Laptop churns through 20 concurrent browsers. The VPS just stores the data.
