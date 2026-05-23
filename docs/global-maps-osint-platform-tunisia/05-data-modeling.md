# 05-data-modeling.md - Data Modeling & Schema

## 1. The Challenge of Global Data
Business data is messy. " Café Paris " vs "Cafe Paris" vs "Le Café Paris".
We need a rigorous Data Normalization pipeline.

## 2. Core Schemas (PostgreSQL / ClickHouse)

We use a **Dual-Schema approach**:
-   **Postgres**: Relational operational data (Users, Teams, Billing, Active Scrape Jobs).
-   **ClickHouse**: The "Global Business Index" (100M+ rows, read-heavy).

### 2.1 The "Business" Model (ClickHouse)

This table is optimized for analytical queries and geospatial filtering.

```sql
CREATE TABLE businesses (
    -- Identification
    uuid UUID,
    google_place_id String, -- Core deduplication key
    
    -- Core info
    name String,
    category String,
    sub_categories Array(String),
    address_full String,
    
    -- Geospatial (H3 Index for speed)
    lat Float64,
    lon Float64,
    h3_index UInt64, -- H3 Resolution 10 for clustering
    
    -- Contact - Normalized
    phone_e164 String, -- +12125550199
    website_url String,
    emails Array(String),
    social_profiles Map(String, String), -- {'linkedin': '...', 'facebook': '...'}
    
    -- Meta
    review_count UInt32,
    rating Float32,
    scraped_at DateTime,
    
    -- Enrichment Status
    enrichment_level Enum8('NONE'=0, 'BASIC'=1, 'FULL'=2)
) 
ENGINE = MergeTree()
ORDER BY (h3_index, category, rating);
```

### 2.2 The "Job" Model (Postgres)

Used by the backend to track user requests.

```sql
CREATE TABLE scrape_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    status VARCHAR(20) CHECK (status IN ('PENDING', 'RUNNING', 'COMPLETED', 'FAILED')),
    bounds GEOMETRY(Polygon, 4326), -- The search area
    query VARCHAR(255),
    total_leads_found INT DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

## 3. Normalization Strategies

### 3.1 Phone Numbers
**Problem**: formats vary wildly: `(030) 123 456`, `+49 30 123456`, `030/123456`.
**Solution**: Use Google's `libphonenumber`.
-   Input: Raw string + Country Code (derived from Address/G-Maps).
-   Output: E.164 format (`+4930123456`).

### 3.2 Address Parsing
**Problem**: Google gives a formatted string "Am Hof 12, 1010 Wien, Austria".
**Solution**: We trust Google's structural breakdown usually, but for consistency we re-parse using `libpostal` (if self-hosting) or simple regex heuristics if Google's structured components are missing.
We MUST extract `country_code` (ISO-2) to enable per-country filtering.

## 4. Deduplication Logic

**The "Upsert" Strategy**:
1.  **Primary Key**: `google_place_id`.
    -   If we scrape a ID that exists, we **Merge** the new data.
    -   *Merge Logic*: Standard fields (Phone, Address) overwrite old ones. Enriched fields (Emails) are additive.
2.  **Cross-Directory Logic**:
    -   If importing from Facebook/Yelp, we usually don't have a Place ID.
    -   **Fuzzy Match**: Calculate Levenshtein distance on `name` AND Haversine distance on `lat/lon`.
    -   Threshold: Name Similarity > 80% AND Distance < 50 meters -> Treat as same entity.
