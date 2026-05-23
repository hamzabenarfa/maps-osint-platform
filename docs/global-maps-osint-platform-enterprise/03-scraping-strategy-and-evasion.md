# 03-scraping-strategy-and-evasion.md - Scraping Strategy & Evasion

## 1. Search Strategy: The Recursive Grid (Quadtree)

Searching specifically for "Restaurants in New York" will never return all results because Google hard-limits list results (variable, usually ~120-200 per search). To get 100% coverage, we must use a **Recursive Grid Search**.

### The Algorithm
1.  **Input**: A Bounding Box (Lat/Lng NE, Lat/Lng SW) and a Search Term ("Cafe").
2.  **Action**: Search the center of the box with a radius covering the box.
3.  **Check**:
    -   **Count < Limit**: We likely found everything. Extract and Stop.
    -   **Count >= Limit (e.g., 20+ or "End of list reached" indicator)**: The area is too dense. We are missing data.
4.  **Recurse**: Split the Bounding Box into 4 equal sub-quadrants (NE, NW, SE, SW). Schedule a search for each.

### Pseudo-Code (Grid Logic)

```typescript
async function recursiveScan(bbox: BBox, keyword: string, depth: number) {
  if (depth > MAX_DEPTH) {
    console.warn("Max depth reached, potentially missing data");
    return;
  }

  const results = await searchGoogleMaps(bbox.center, keyword);
  
  // Google typically stops showing "Next Page" after ~120 results
  const isSaturated = results.count >= 120; 

  if (isSaturated) {
    const quadrants = splitBBox(bbox); // Returns 4 smaller BBoxes
    for (const quad of quadrants) {
      await workflow.schedule('scan-tile', { bbox: quad, keyword, depth: depth + 1 });
    }
  } else {
    await saveResults(results.items);
  }
}
```

## 2. Evasion & Anti-Fingerprinting

Google Maps is aggressive. Standard Puppeteer scripts fail immediately.

### 2.1 The Browser Fingerprint
We use **Playwright** with `playwright-extra` and `puppeteer-extra-plugin-stealth`.
**Critical Configuration**:
-   **User-Agent**: Must match the exact Chrome version of the binary.
-   **WebGL Vendor**: Override to "Intel Inc." or "NVIDIA Corporation" (never "Google SwiftShader" or "Mesas").
-   **Navigator**: Hardware concurrency must be > 1. `navigator.webdriver` must be false.

### 2.2 Proxy Strategy & Economics
There are two distinct types of traffic:
1.  **Google Maps Traffic**: Extremely High Security.
    -   **Solution**: **Residential Rotating Proxies** (e.g., Bright Data, Smartproxy).
    -   **Cost**: ~$5-10/GB.
    -   **Optimization**: Do not load images (saves 95% bandwidth). Block `*.png`, `*.jpg`, `googleusercontent.com`.
2.  **Target Website Traffic**: Low/Medium Security.
    -   **Solution**: **Datacenter IPs** (e.g., Webshare, Rayobyte).
    -   **Cost**: ~$0.50/GB or flat rate.
    -   **Logic**: Try Datacenter first. If 403/Captcha, retry with Residential.

## 3. Failure Handling
-   **Consent Popups**: Google EU/GDPR popups are dynamic. We inject cookies (`CONSENT=YES+...`) before navigation to bypass them entirely.
-   **DOM Changes**:
    -   We use **XPath** rather than CSS classes (which are obfuscated like `.class-Ax7z`).
    -   Better: Use ARIA labels (`aria-label="Phone number"`) which are required for accessibility and rarely change.
-   **Soft Bans**: If Google serves 0 results for a known dense area, the IP is flagged.
    -   **Action**: Rate limiting signal sent to Orchestrator + Rotate Proxy Session immediately.
