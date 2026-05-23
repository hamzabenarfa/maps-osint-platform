# 06-storage-layer.md - Storage & Database (VPS Edition)

## 1. The Database: Postgres 16

For the Tunisia scale (~100k-500k leads), **ClickHouse is overkill**.
We will use a tuned PostgreSQL instance on the same VPS.

### 1.1 Config & Tuning (4GB RAM System)
-   `shared_buffers`: 1GB (25% of RAM).
-   `work_mem`: 16MB.
-   `maintenance_work_mem`: 128MB.
-   **PostGIS**: Essential for "Find businesses in this Polygon".

### 1.2 Schema Adaptation
We can keep the "Businesses" table in Postgres for now.
To optimize "Text Search" (e.g. "Find 'Plumber'"), we use a `GIN` index on `to_tsvector`.

```sql
-- Efficient Geospatial Index
CREATE INDEX idx_businesses_geo ON businesses USING GIST (location);

-- Efficient Search Index
CREATE INDEX idx_businesses_search ON businesses USING GIN (to_tsvector('english', name || ' ' || category));
```

## 2. Object Storage: Cloudflare R2

We do **not** use the VPS disk for storage (it fills up fast).
We use **Cloudflare R2**.

-   **Why?**
    -   S3 Compatible (Use standard AWS SDK).
    -   **Zero Egress Fees**: We can download the data 1000 times without paying.
    -   Cheaper storage than AWS.

### 2.1 Bucket Structure
-   `s3://raw-html/{job_id}/{url_hash}.html.gz` (Evidence)
-   `s3://exports/{user_id}/{export_id}.csv` (User Downloads)

## 3. Backups
-   **Database**: `pg_dump` every 6 hours -> pipe to `rclone` -> Upload to R2.
-   **Code**: Git (GitHub/GitLab).

## 4. Migration to Global
When we hit >5M rows, Postgres will slow down for analytical queries ("Count businesses by City").
**At that point**:
1.  Spin up a small ClickHouse server ($20/mo).
2.  Use `MaterializedPostgreSQL` engine in ClickHouse to sync automatically.
