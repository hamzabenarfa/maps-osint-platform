# 09-frontend-map-architecture.md - Mapbox & Frontend Architecture

## 1. The Rendering Problem
Rendering 50,000 DOM nodes (markers) kills the browser.
Rendering 50,000 GeoJSON points in Mapbox is better but still sluggish on low-end devices.

## 2. The Solution: Server-Side Vector Tiles (MVT)

We do not send JSON arrays to the client. We send **Protocol Buffers** (pbf/MVT).

### Architecture
1.  **Mapbox GL JS** (Client) requests a tile: `GET /tiles/{z}/{x}/{y}.pbf`.
2.  **API Gateway** proxies this to a **Tile Server**.
3.  **Tile Server** queries ClickHouse.
    -   Query: `SELECT ST_AsMVT(...) FROM businesses WHERE public.ST_TileEnvelope(...)`.
4.  **ClickHouse** generates the binary tile instantly.

### Clustering Strategy
-   **Zoom 0-10 (Global/City View)**: The Tile Server asks ClickHouse to aggregate.
    -   `SELECT h3_to_parent(h3_index, resolution) as cell, count(*) ... GROUP BY cell`.
    -   Returns hexagons with counts, not individual points.
-   **Zoom 11-22 (Street View)**: Return raw points.

## 3. Frontend Tech Stack
-   **Framework**: Next.js (App Router).
-   **Map Lib**: `react-map-gl` (Uber's wrapper) or native `mapbox-gl`.
-   **State Management**: `Zustand` (for handling filters like "Rating > 4").

## 4. UX Implementation Details
-   **"Search as I Move"**:
    -   Trigger: `onMoveEnd`.
    -   Debounce: 500ms.
    -   Action: Re-fetch the `count` stats for the visible viewport.
-   **Popup Handling**:
    -   Do not preload data for 50k points.
    -   On `click` event of a vector point -> `GET /businesses/{id}` to fetch full details.

### Code Snippet: React Map

```jsx
<Map
  initialViewState={{...}}
  mapStyle="mapbox://styles/mapbox/dark-v11"
>
  <Source id="businesses" type="vector" tiles={["https://api.platform.com/tiles/{z}/{x}/{y}.pbf"]}>
    <Layer
      id="business-circles"
      type="circle"
      paint={{
        'circle-radius': 4,
        'circle-color': [
          'match',
          ['get', 'enrichment_status'],
          'FULL', '#00FF00', // Green if enriched
          '#666666' // Grey if not
        ]
      }}
    />
  </Source>
</Map>
```
