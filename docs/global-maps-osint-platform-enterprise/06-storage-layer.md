# 06-storage-layer.md - Storage & Database Architecture

## 1. The Database Decision

We need to support two conflicting workloads:
1.  **High-velocity Writes**: 50k+ inserts/hour during scraping.
2.  **Low-latency Geographical Reads**: "Find points in this polygon" on 100M+ records.

### Options Considered
-   **Supabase / Firebase**: Great DX, but **Prohibitively Expensive** at 100M records. PostGIS on a shared tier won't scale to complex geo-joins on that volume.
-   **DynamoDB**: Good for scale, terrible for geospatial querying (Geo-library is clunky).
-   **Elasticsearch**: Good for search, heavy on RAM/CPU.
-   **ClickHouse**: **Winner**. Designed for log/event data but insanely fast for filtered aggregation ("Count businesses by city").

## 2. The Hybrid Architecture

**Verdict**: Self-hosted Postgres (RDS/CloudSQL) for Ops + Managed ClickHouse (or Self-Hosted) for Data.

### 2.1 Why ClickHouse?
-   **Compression**: Storing 100M text-heavy records in Postgres might take 500GB+. ClickHouse compression is superior (often 10x), shrinking this to ~50GB.
-   **Vector Tiles**: We can generate MVT (Mapbox Vector Tiles) directly from ClickHouse using `hex` grids or simple point queries faster than PostGIS for massive datasets.
-   **Cost**: A 3-node ClickHouse cluster on cheap instances handles billions of rows. To do this in Postgres requires expensive, high-RAM instances.

## 3. Storage Hierarchy (The "Data Lake")

We don't just dump into the DB. We keep the raw evidence.

1.  **Tier 1: S3 / MinIO (The Lake)**
    -   **Format**: JSON Lines (`.jsonl.gz`).
    -   **Path**: `/raw-scrapes/{date}/{job_id}/{tile_id}.jsonl.gz`.
    -   **Purpose**: If we mess up parsing or our DB schema changes, we can **Replay** these files. This is the "Source of Truth".

2.  **Tier 2: Kafka / Redpanda (The Stream)**
    -   **Purpose**: Buffer between Scrapers and Databases. Decouples the high-speed scraping from potential DB write bottlenecks (though ClickHouse rarely bottlenecks).

3.  **Tier 3: ClickHouse (The Warehouse)**
    -   **Table Engine**: `ReplacingMergeTree`.
    -   **Purpose**: The live API reads from here.

## 4. Failure Recovery

**Scenario**: The Database Cluster crashes.
1.  Scrapers continue working; they write to S3 and push to Kafka.
2.  Kafka buffers messages (retention set to 7 days).
3.  Once DB is back, consumers drain the Kafka topic and catch up. **Zero Data Loss**.
