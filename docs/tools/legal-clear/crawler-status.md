# Crawler Status & v2 Plan

## Current State (May 2026)

The `fl_forms_crawler.py` was fixed to use the updated Camofox API (added `sessionKey` field in `POST /tabs`). The fix is committed and pushed to GitHub.

However, the crawler yields **0 forms** from all 117 county/circuit/state sources. The problem is fundamental:

### Root Cause: JavaScript SPAs

County and circuit court websites are JavaScript-heavy single-page applications. Form links are NOT in the initial DOM — they're hidden behind:

- **Expandable accordion sections** ("Family Court", "Domestic Violence", etc.)
- **Button-triggered content** that loads via AJAX/fetch
- **Multi-page form wizards** where each step loads new content

The crawler's approach (`GET /tabs/:tabId/links`) only captures links present in the initial page snapshot. It does not interact with the page (click, expand, wait for content).

### Example: Circuit 19

At `https://www.circuit19.org/forms-and-checklists/`, the page has headings like "Family Court", "Domestic Violence", "Probate" but no visible form links. The snapshot shows 28 interactive elements (buttons like "Open Judges & Divisions") but zero PDF links in the link list. The actual forms are behind these expandable sections.

### What Does Work

- **73 Supreme Court PDFs** — downloaded directly from flcourts.gov via known download IDs in `auto_fill.py`
- **52 circuit-specific PDFs** — previously scraped from Circuits 5, 10, 11, and 19 via manual collection

## v2 Plan

Two options to research (cron reminder set for June 12, 2026):

### Option 1: Interactive Crawler

Rewrite the crawler to use Camofox's click/interaction API:
1. Load each source page
2. Scan the snapshot for expandable sections (buttons, accordions)
3. Click each section to reveal content
4. Wait for content to render
5. Harvest newly visible form links
6. Close and move to next source

**Challenge:** Each county/circuit site has a different DOM structure. May need per-site selectors or a heuristic-based approach.

### Option 2: Manual Collection

Browse the remaining 17 circuit sites manually and collect form links. This is lower-engineering-effort but doesn't scale for ongoing maintenance as forms get updated.

## Form Inventory

| Source | Count | Status |
|--------|-------|--------|
| Supreme Court PDFs | 73 | Downloaded |
| Circuit 5 PDFs | 20 | Downloaded + cataloged |
| Circuit 10 PDFs | 6 | Downloaded + cataloged |
| Circuit 11 PDFs | ~16 | Downloaded, not yet cataloged |
| Circuit 19 PDFs | 10 | Downloaded + cataloged |
| Other circuits (1-4, 6-9, 12-18, 20) | 0 | Not covered |

**Total: ~125 forms, covering 4 of 20 circuits for local forms.**

## Relevant Files

- Script: `/home/hermes/wiki/scripts/fl_forms_crawler.py`
- Sources: `/home/hermes/wiki/scripts/sources.json` (117 URLs)
- Crawl log: `/home/hermes/wiki/raw/forms/crawled/crawl.log`
- Circuit catalog: `/home/hermes/wiki/raw/forms/circuit_forms_catalog.json`
