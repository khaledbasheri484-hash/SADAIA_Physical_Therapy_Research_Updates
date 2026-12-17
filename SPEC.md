# Technical Specification Document (SPEC)
**Project Name:** Physical Therapy Research Updates Tracker (MVP v1.0)  
**Based On:** PRD v1.0 (English)  
**Target Environment:** Zero-Cost Cloud Hosting (Read-Only Web Application)  
**Document Version:** 1.0  

---

## 1. System Architecture Overview
To ensure **zero ongoing cost**, **zero server maintenance** for a non-technical owner, and **strict read-only access**, the system uses a **Static Site + Automated Scheduled Data Pipeline (JAMstack)** architecture:

1. **Automated Weekly Worker (GitHub Actions):** Runs on a scheduled cron job every Saturday to fetch the latest 5 studies from each of the 4 approved sources.
2. **Static Data Store (`data/studies.json`):** The worker overwrites a single JSON file in the repository with the newly fetched studies (maximum 20 items total).
3. **Static Read-Only Frontend (Vercel / GitHub Pages):** A lightweight, responsive static web application reads `data/studies.json` and renders the studies cleanly in English. Because there is no public database write-endpoint or admin login panel, read-only permissions are enforced at the architectural level.

```
+-------------------------------------------------------------------+
|                   External Approved Sources (4)                   |
|  [PubMed API]   [JOSPT RSS]   [PEDro Public]   [APTA Public]      |
+-------+--------------+--------------+---------------+-------------+
        |              |              |               |
        +--------------+-------+------+---------------+
                               | (Every Saturday via Cron)
                               v
+-------------------------------------------------------------------+
|               GitHub Actions (Automated Python Worker)            |
|  - Fetches top 5 newest studies per source (Max 20 total)         |
|  - Validates required 5 fields & URL format                       |
|  - Overwrites data/studies.json (No historical archive)           |
+------------------------------+------------------------------------+
                               | (Git Commit Triggers Auto-Deploy)
                               v
+-------------------------------------------------------------------+
|          Cloud Static Hosting (Vercel or GitHub Pages)            |
|  - Serves static HTML/CSS/JS + data/studies.json                  |
|  - Accessible via unlisted private URL (Read-Only for all users)  |
+-------------------------------------------------------------------+
```

---

## 2. Technology Stack & Cost Breakdown
All selected services operate on **100% free tiers** suitable for an internal MVP with low-to-moderate traffic:

| Component | Selected Technology | Cost | Rationale |
| :--- | :--- | :--- | :--- |
| **Source Code & Data Storage** | **GitHub** (Free Private Repository) | **$0 / month** | Stores application code and the overwritten `studies.json` file; keeps the project private. |
| **Scheduled Automation** | **GitHub Actions** (Cron Workflow) | **$0 / month** | Free tier includes 2,000 automation minutes/month (this job uses < 5 minutes/month). |
| **Data Fetcher Script** | **Python 3.11** (`requests`, `feedparser`, `beautifulsoup4`) | **$0 / month** | Industry-standard libraries for calling APIs, parsing RSS feeds, and extracting structured HTML metadata. |
| **Frontend Web App** | **HTML5, Tailwind CSS, Vanilla JavaScript** (or Next.js Static Export) | **$0 / month** | Fast loading on desktop and mobile; zero backend runtime required. |
| **Cloud Hosting & SSL** | **Vercel** (Free Hobby Plan) or **GitHub Pages** | **$0 / month** | Free HTTPS hosting, automatic deployment on update, and shareable unlisted URL. |

---

## 3. External Source Integration Strategy
The automated worker fetches **strictly the latest 5 studies** from each of the four approved sources and ignores all other domains:

### 3.1 PubMed (NCBI E-utilities API)
* **Integration Method:** Official REST API (`esearch.fcgi` + `efetch.fcgi` in XML/JSON format).
* **Cost & Auth:** Free public API (optional free NCBI API key increases rate limits from 3 to 10 requests/sec).
* **Query Logic:** Filter by `"Physical Therapy Specialty"[MeSH] OR "Physical Therapy Modalities"[MeSH]`, sorted by `pub+date`, `retmax=5`.
* **Extracted Fields:** `ArticleTitle`, `PubDate`, `Journal.Title`, `AbstractText`, and constructed direct URL (`https://pubmed.ncbi.nlm.nih.gov/{PMID}/`).

### 3.2 JOSPT.ORG (Journal of Orthopaedic & Sports Physical Therapy)
* **Integration Method:** Official Current Issue / Ahead-of-Print RSS Feed (`https://www.jospt.org/action/showFeed?type=etoc&feed=rss&jc=jospt`).
* **Cost & Auth:** Free public RSS feed; no API key required.
* **Query Logic:** Parse top `5` `<item>` entries from the RSS XML.
* **Extracted Fields:** `<title>`, `<dc:date>` / `<pubDate>`, Source hardcoded as `"JOSPT"`, `<description>` (Abstract), and `<link>` (Direct URL).

### 3.3 PEDro (Physiotherapy Evidence Database)
* **Integration Method:** Lightweight HTML Parser / Feed Scraper targeting PEDro's public "Latest Research / Evidence in your inbox" update page (`https://pedro.org.au/english/browse-latest-research-pedro-evidence-inbox/`).
* **Cost & Auth:** Free; no public REST API exists for PEDro, so respectful weekly HTTP GET parsing (1 request/week) is the lowest-cost compliant method.
* **Query Logic:** Extract the first `5` study records listed in the latest update block.
* **Extracted Fields:** Study Title, Publication Date, Journal Name (`PEDro` + original journal), Abstract text (or summary snippet if full abstract sits behind external publisher), and Direct PEDro Record URL.

### 3.4 APTA (American Physical Therapy Association)
* **Integration Method:** Lightweight HTML Parser targeting APTA's public News / Research highlights feed (`https://www.apta.org/news` filtered by research/clinical studies) or *PTJ (Physical Therapy & Rehabilitation Journal)* RSS feed (`https://academic.oup.com/rss/site_5351/3213.xml`).
* **Cost & Auth:** Free; uses public RSS/HTML endpoints without paid subscriptions.
* **Query Logic:** Retrieve top `5` research entries.
* **Extracted Fields:** Title, Publication Date, Source (`APTA` / `PTJ`), Abstract/Summary, and Direct Source URL.

---

## 4. Data Schema & Retention Policy
* **Retention Policy (Weekly Overwrite):** Every Saturday, the pipeline **completely replaces** the previous week's dataset with the newly fetched studies. No historical archive is maintained.
* **Volume Cap:** Strictly **5 studies per source** (maximum **20 studies** displayed at any time).
* **Language:** Stored and rendered strictly in **English** as received from the source.

### JSON Data Model (`data/studies.json`)
```json
{
  "last_updated_utc": "2026-12-19T06:00:00Z",
  "total_studies": 20,
  "studies": [
    {
      "id": "pubmed-39876543",
      "source": "PubMed",
      "journal": "Physical Therapy",
      "title": "Effectiveness of Early Mobilization in Post-Operative Hip Fracture Rehabilitation",
      "published_date": "2026-12-15",
      "abstract": "Background: Early mobilization protocols... Objective: To evaluate... Results: Significant improvement...",
      "direct_url": "https://pubmed.ncbi.nlm.nih.gov/39876543/"
    }
  ]
}
```

---

## 5. Automation & Scheduling Specification
* **Schedule Trigger:** GitHub Actions `schedule` event configured via cron syntax to run every Saturday at `06:00 UTC` (`09:00 AST` Riyadh Time).
* **Cron Expression:** `0 6 * * 6`
* **Execution Steps:**
  1. Checkout repository.
  2. Run `python scripts/fetch_studies.py`.
  3. Validate that each source returned up to 5 valid records and every record contains a valid `http://` or `https://` URL.
  4. If a single source temporarily fails or times out, retain an error notice for that source in metadata without crashing the remaining sources.
  5. Overwrite `data/studies.json` and commit changes automatically (`chore: weekly Saturday research update`), triggering an instant automatic redeployment on Vercel/GitHub Pages.

---

## 6. Frontend UI & Security/Access Controls
### 6.1 User Interface Requirements
* **Header:** Displays application title, last update timestamp (e.g., *"Updated: Saturday, Dec 19, 2026"*), and source badges (`PubMed`, `PEDro`, `APTA`, `JOSPT`).
* **Study Cards (20 items max):** Grouped by source or sorted by date, displaying:
  * Source Badge & Journal Name
  * Study Title (English)
  * Publication Date
  * Expandable or full English Abstract
  * Prominent **"Verify on Original Source ↗"** button opening `direct_url` in a new browser tab (`target="_blank" rel="noopener noreferrer"`).
* **Responsive Design:** Mobile-friendly single-column layout on phones and clean card grid on desktop browsers.

### 6.2 Access & Permission Enforcement
* **Read-Only Guarantee:** The web application has no database write APIs, no forms, no edit/delete buttons, and no user account management.
* **Private Sharing:** Hosted on Vercel with an unlisted/obscured project URL shared privately by the owner with interested colleagues (optional simple shared-password protection via Vercel Deployment Protection or static client-side passphrase gate if desired in future).

---

## 7. Verification & Acceptance Testing Plan
Before releasing the MVP link to colleagues, the owner will verify:
1. **Source Audit:** Confirm all displayed studies belong exclusively to PubMed, PEDro, APTA, and JOSPT.ORG.
2. **Count & Overwrite Check:** Confirm at most 5 studies appear per source (≤ 20 total) and that old studies are replaced after the Saturday run.
3. **Field Completeness Check:** Inspect each card to confirm Title, Publication Date, Journal/Source Name, English Abstract, and Direct Link are present and readable.
4. **Link Verification:** Click the direct link on sample entries from each of the 4 sources to verify they open the exact source page without broken links (HTTP 200).
5. **Read-Only Check:** Confirm no user can modify, add, or delete any entry from the web interface.
