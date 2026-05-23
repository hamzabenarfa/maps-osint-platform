# 10-global-scaling-infrastructure.md - Infrastructure & Scaling

## 1. Deployment Topology

We deploy to a **Single Region** (e.g., AWS `us-east-1` or GCP `us-central1`).
*Justification*: Data locality. The latency between a Scraper Worker (US) and a Proxy Exit Node (Germany) is negligible compared to the 3-second page load time of Google Maps. Multi-region database replication enhances complexity/cost without significant scraping benefits.

## 2. Kubernetes Cluster Design

We use a managed K8s service (EKS/GKE) with distinct **Node Pools**.

### Pool A: `system-pool` (On-Demand)
-   **Workload**: Temporal Server, ClickHouse (if self-hosted), API Gateway, Redis.
-   **Why On-Demand?** These cannot tolerate random interruptions.

### Pool B: `scraper-pool` (Spot Instances)
-   **Workload**: Playwright Worker Pods.
-   **Instance Types**: `c6g.xlarge` (AWS Graviton) or `t3.medium`.
-   **Autoscaling**: KEDA (Kubernetes Event-driven Autoscaling).
    -   Trigger: Length of the Temporal Task Queue.
    -   If Queue > 1000 -> Scale up nodes.

## 3. Storage Infrastructure
-   **Postgres**: Managed RDS (Multi-AZ for safety).
-   **ClickHouse**: ClickHouse Cloud (Serverless) or Self-Hosted on `system-pool` with Persistent Volumes (NVMe SSD).
-   **S3**: Standard Standard-IA (Infrequent Access) for raw scrape logs.

## 4. Terraform Example (Node Pools)

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  
  eks_managed_node_groups = {
    system = {
      min_size     = 2
      max_size     = 5
      instance_types = ["t3.xlarge"]
      capacity_type  = "ON_DEMAND"
    }

    scrapers_spot = {
      min_size     = 0
      max_size     = 50
      instance_types = ["c6g.xlarge", "c6g.2xlarge"]
      capacity_type  = "SPOT"
      labels = {
        role = "scraper"
      }
      taints = [{
        key    = "workload"
        value  = "scraper"
        effect = "NO_SCHEDULE"
      }]
    }
  }
}
```

## 5. Global Traffic Routing
While our servers are in US-East, our **Proxies** are global.
-   We inject the `timezone` and `locale` into the Playwright Context based on the Target Tile, not the Server Location.
-   If scanning Berlin -> Use DE Proxy, set Timezone `Europe/Berlin`, accept-language `de-DE`.
