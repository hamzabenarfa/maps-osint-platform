# 11-security-and-compliance.md - Security & GDPR

## 1. The Legal Reality of OSINT
We are scraping **Public Business Data**.
However, "John Doe, Electrician" with a mobile number is technically PII (Personally Identifiable Information) under GDPR.

## 2. Compliance Strategy: "Legitimate Interest"
We operate under GDPR Recital 47 (Direct Marketing as Legitimate Interest).
To remain compliant, we must:

1.  **Source Attribution**: Always store *where* we found the data (URL + Date).
2.  **Right to be Forgotten (RTBF)**:
    -   If a user requests deletion, we must scrub them.
    -   **Implementation**: A `suppression_list` table (hashed emails/domains).
    -   Scraper checks this list *before* writing to DB.

## 3. Data Security
-   **Encryption**:
    -   At Rest: Database disks are encrypted (AWS KMS).
    -   In Transit: TLS 1.3 everywhere.
-   **Access Control**:
    -   Developers cannot access Production DBs directly. Use Bastion Hosts or temporal access grants.
    -   API Keys: Rolled automatically every 90 days.

## 4. Anti-Abuse (Protecting the Platform)
-   **Rate Limiting**: Prevent competitors from scraping our Scraper.
-   **Export Limits**: Max 50k rows per csv export to prevent "Database Dump" theft.
-   **Audit Logs**: Track every `GET /business/{id}` query by UserID.

## 5. Google Terms of Service
We are violating Google Maps ToS.
**Mitigation**:
-   We do not use a logged-in Google Account.
-   We do not use the Google Maps API Key.
-   This is a "Cat and Mouse" game. If Google sends a Cease & Desist, we must be prepared to switch datasources (e.g., Bing Maps, YellowPages, Facebook Places) immediately.
