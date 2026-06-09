# County Clerk Site Batch Scraping with Firecrawl

## Problem
County clerk sites are JS-rendered SPAs. The old Camofox crawler (`fl_forms_crawler.py`) got 0 results because form links are hidden behind accordion sections. Firecrawl handles JS rendering and returns clean link arrays.

## Two-Stage Pattern

### Stage 1: Scrape Homepages

```bash
cd /home/hermes/workspace/legal-clear
python3 forms-harvest/batch_scrape.py
```

This loops through counties, calling `firecrawl scrape "<clerk_url>" --only-main-content --format links` and saving to `.firecrawl/<county>_home.json`. Rate limit: 2 concurrent scrapes, ~2s per county.

### Stage 2: Extract Form Links + Download PDFs

```bash
/home/hermes/.hermes/hermes-agent/venv/bin/python forms-harvest/stage2_scrape.py
```

For each `*_home.json`:
1. Extract links containing keywords: `form`, `self-help`, `pro-se`, `packet`, `checklist`, `documents`
2. Direct PDF links → download immediately, hash, dedup, register
3. Form page links → Firecrawl scrape each, extract PDF links, download

### Key Lessons

- **Use venv Python** — the system Python may lack `requests`. Always use `/home/hermes/.hermes/hermes-agent/venv/bin/python` or `uv pip install` the deps.
- **Don't use subagents** — 10-minute timeout kills them mid-crawl. Use `terminal(background=True, notify_on_complete=True)`.
- **Common failures**: Some county PDFs return 403 (CMS blocking) or 404 (stale links). These are expected — just log and continue.
- **5 permanently broken counties**: Glades, Indian River, Putnam, Seminole, Wakulla — clerk domains don't resolve or are defunct.
- **County trigger quality**: Auto-generated triggers are 1.0 avg per form. Statewide Tier 1 forms get 3-5 rich variants from the dataset's case-type mappings.

## Dependency Loop Pattern

For long-running batch processes where you need to check progress:
```bash
# Start
terminal(background=True, notify_on_complete=True)
# Check mid-run
wc -l data/forms.jsonl
python3 -c "import json; counties=set(); [counties.add(json.loads(l)['county']) for l in open('data/forms.jsonl') if l.strip() and json.loads(l).get('county')]; print(len(counties), sorted(counties))"
```
