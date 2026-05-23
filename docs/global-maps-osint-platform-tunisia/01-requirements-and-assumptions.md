# 01-requirements-and-assumptions.md - Requirements & Definition of Done

## 1. Core Functional Requirements

### 1.1 Discovery (The "Search")
-   **Grid Search**: The user selects a bounding box (e.g., "Berlin") and a detailedness level. The system generates sub-tiles to scan.
-   **Keyword Search**: Traditional search (e.g., "Plumbers in New York").
-   **Deduplication**: The system must identify that "Starbucks, Alexanderplatz" found in Tile A is the same as "Starbucks, Berlin" found in Tile B.

### 1.2 Extraction (The "Scrape")
-   **Fields**: Business Name, Address, Category (G-Maps format), Phone, Website, Claimed Status, Review Count, Average Rating, Latitude/Longitude, Opening Hours, "Popular Times" histogram.
-   **Images**: Capture 1 representative photo URL (hosted on Google, do not download binary unless requested to avoid storage bloat).

### 1.3 Enrichment (The "Waterfall")
-   **Scope**: For every business with a website.
-   **Level 1 (Free)**: Visit website. Extract emails, phone numbers, social links (LinkedIn/Insta/FB), and meta tags.
-   **Level 2 (Technical)**: DNS Check (MX Records present?), Technology stack detection (built with WordPress/Shopify?).
-   **Level 3 (Paid - Optional)**: If email not found AND business > 4 stars, hit a cascade of APIs (Hunter -> Apollo -> Dropcontact).

### 1.4 Delivery (The "View")
-   **Geospatial Querying**: "Show me restaurants within 5km of this point."
-   **Attribute Filtering**: "Rating > 4.5 AND Emails Present = True AND Website contains 'booking'."
-   **Export**: CSV/JSON/GeoJSON export of up to 50k records/batch.

## 2. Non-Functional Constraints (The "Scale")

-   **Data Volume**:
    -   Target: 100M+ unique businesses.
    -   Daily Ingest: ~2M records during active campaigns.
-   **Throughput**: 50,000 enqueued tasks solved per hour.
-   **Latency**:
    -   UI Map Pan/Zoom: < 200ms.
    -   Scrape Job Start: < 5s from click.
-   **Cost Goals**:
    -   Infrastructure: < $500/month (excluding massive proxy usage).
    -   Operational Cost per Record: < $0.001 (Raw), < $0.01 (Enriched).

## 3. Assumptions & "Definition of Done"

### 3.1 Assumptions
-   **Residential Proxies**: We assume access to a residential proxy network (BrightData/Smartproxy) is available and funded.
-   **Google DOM Stability**: We acknowledge Google changes Selectors weekly. The architecture must allow "Hot Swapping" of selector configs without redeploying code.
-   **Legal**: We only scrape **Public Data** (OSINT). We do not hack, brute-force login, or bypass authentication walls.

### 3.2 Definition of Done (v1.0)
-   [ ] A user can draw a polygon on the map.
-   [ ] The system decomposes the polygon into search tasks.
-   [ ] 95% of businesses in the area are found.
-   [ ] Data is enriched with emails where visible on public websites.
-   [ ] Data is searchable in the UI within 60 seconds of extraction.
