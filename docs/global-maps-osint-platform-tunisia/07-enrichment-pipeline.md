# 07-enrichment-pipeline.md - The Enrichment Waterfall

## 1. The Economics of Enrichment

Paid APIs (Hunter, Apollo, Clearbit) charge $0.05 - $0.25 per match.
Scraping 50k leads and enriching them all via API would cost **$2,500 - $12,000**.
**This is unacceptable.** Our budget is closer to $0.01 per lead.

## 2. The Waterfall Strategy

We implement a rigorous priority queue for finding contact info.

### Step 1: The "Homebrew" Scrape (Cost: ~$0.001)
-   **Action**: Playwright visits the homepage.
-   **Logic**:
    1.  Extract `mailto:` links.
    2.  Extract `tel:` links.
    3.  Extract Social Links (Facebook, Instagram, LinkedIn).
    4.  Heuristic: Look for a "Contact" or "Impressum" (German/EU) page link. If found, visit it and repeat extraction.
    5.  Heuristic: Check `security.txt` (often contains security contacts).

### Step 2: Protocol Checks (Cost: $0)
-   **MX Record**: Does `domain.com` have mail servers?
-   **DMARC/SPF**: Is it a real business domain or a parked one?

### Step 3: Pattern Prediction (Cost: $0)
-   **Logic**: If we found the owner's name "John Doe" on LinkedIn, try standard permutations:
    -   `john@domain.com`
    -   `j.doe@domain.com`
    -   Verify these via SMTP Handshake (VRFY) - *Caution: risky, often blocked.*

### Step 4: The Paid API (Cost: High)
-   **Trigger**: ONLY if `emails` list is empty AND `User.plan == 'ENTERPRISE'` AND `Business.rating > 4.0`.
-   **Provider**: Use an aggregator or specific cheaper APIs first (ResultLinks, etc) before hitting premium ones like Apollo.

## 3. Pseudo-Code: The Enrichment Logic

```typescript
async function enrichBusiness(b: Business): Promise<EnrichedData> {
  const result = { emails: [], socials: [] };

  // Step 1: Visit Website
  if (b.website) {
    const pageData = await scrapeContactPage(b.website);
    result.emails.push(...pageData.emails);
    result.socials.push(...pageData.socials);
  }

  // Cost Optimization: Stop if we have data
  if (result.emails.length > 0) return result;

  // Step 4: Paid Fallback
  if (shouldUsePaidEnrichment(b)) {
    const apiData = await hunterApi.search(b.domain);
    result.emails.push(...apiData);
  }

  return result;
}
```

## 4. Failure Handling within Enrichment
-   **Website Down / Timeout**: Mark `enrichment_status: 'FAILED_Connection'`. Do NOT retry infinitely.
-   **WAF Blocking**: Many sites block bots. If we get a 403, we try **one** retry with a Residential Proxy. If that fails, we give up on Step 1.
