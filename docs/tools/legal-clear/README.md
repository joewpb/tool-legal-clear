# legal-clear

Florida Pro Se legal form finder + PDF auto-fill engine — interview users, identify forms, auto-populate fillable PDFs, and generate ready-to-submit court documents. Covers all 20 circuits and 67 counties.

---

## Narrative

# Legal Clear — Florida Pro Se Form Finder & Auto-Fill Engine

AI-powered tool for self-represented litigants in Florida. Two-phase pipeline:
1. **Form Finder** — interview user, identify case type, show required forms with plain-English explanations, route to county-specific resources
2. **Auto-Fill Engine** — download fillable PDFs, extract form fields, interview user, populate fields, generate filled PDFs ready to submit

## Important: DIY Florida is Unreliable

The user has confirmed that DIY Florida (myflcourtaccess.com DIY tab) is not being updated and doesn't work reliably. Do NOT recommend it as the primary path. Use this project's PDF auto-fill pipeline instead. Mention DIY Florida only as a backup option when the pipeline doesn't cover a case type.

## When to Use

Use this skill when:
- A user asks about filing legal forms in Florida without a lawyer
- Someone says they're "pro se" or "self-represented" and needs forms
- Someone asks about divorce, custody, child support, eviction, small claims, domestic violence protection, name change, probate, guardianship, or expungement
- Anyone mentions the Legal Clear project
- User needs to actually fill out and generate PDFs, not just find them

## Phase 1: Form Finder (identify what they need)

### Script
```bash
python3 /home/hermes/wiki/scripts/form_finder.py --case <case-id> --county "<County>"
python3 /home/hermes/wiki/scripts/form_finder.py --list   # show all case types
```

### Decision Tree
Walk the user conversationally:

**START** — "What's your legal situation about?"
1. Family or domestic matter (divorce, kids, protection, name change)
2. Housing — eviction or landlord/tenant dispute
3. Someone owes me money
4. Criminal record — expunge or seal
5. Estate, will, probate, or guardianship

**FAMILY** — "What kind of family matter?"
1. Divorce → divorce tree
2. Child custody/time-sharing (unmarried) → custody tree
3. Change existing child support → `child-support-modification`
4. Protection from violence → `domestic-violence-injunction`
5. Change my name → `name-change-adult`

**DIVORCE** — Kids? → Contested? → `divorce-with-children` or `divorce-without-children`
**CUSTODY** — Paternity established? → `child-custody-timesharing`
**HOUSING** — Landlord or tenant? → `eviction-landlord` or `eviction-tenant`
**MONEY** — What kind? → `small-claims`
**ESTATE** — Small (<$75K) / Large / Guardianship → `probate-small-estate` / `probate-full` / `guardianship`
**EXPUNGEMENT** — FDLE certificate? → `expungement-sealing`

After case ID is determined: ask for county, run form_finder.py, present output.

## Phase 2: PDF Auto-Fill Engine (generate filled forms)

### Setup (Debian/Ubuntu)
```bash
sudo apt install -y python3.12-venv
python3 -m venv /home/hermes/wiki/venv
/home/hermes/wiki/venv/bin/pip install pymupdf pdfplumber httpx
```

### Form Catalog
107 forms cataloged across all Florida Supreme Court categories:
- 12.900 series: Attorney/Non-Lawyer Representation & Notices (8 forms)
- 12.901: Divorce petitions (4 forms)
- 12.902: Supporting documents — financial affidavits, UCCJEA, settlements, child support (10 forms)
- 12.903: Answers & counterpetitions (7 forms)
- 12.904-12.905: Support petitions & modifications (5 forms)
- 12.910-12.915: Process, service, summons (9 forms)
- 12.920-12.960: Motions, defaults, enforcement, contempt (16 forms)
- 12.980: Injunctions — domestic, repeat, dating, sexual violence, stalking (5 forms)
- 12.981-12.983: Adoption, name change, paternity (14 forms)
- 12.990-12.993: Final judgments & modifications (10 forms)
- 12.995-12.996: Parenting plans & income deduction (6 forms)
- 7.300 series: Small claims (14 forms)

Full catalog: `/home/hermes/wiki/raw/forms/form_fields.json`

### How Form Filling Works
Florida Supreme Court forms are fillable PDFs with named AcroForm fields. pymupdf can:
1. Read all field names, types (text/checkbox/radio), and values
2. Set field values programmatically
3. Save a filled copy

**Tested forms with field counts:**
| Form | Fields | Type |
|------|--------|------|
| 12.901(b)(1) | 146 | Divorce with children |
| 12.902(b) | 300 | Short financial affidavit |
| 12.902(c) | 999 | Long financial affidavit |
| 12.902(d) | 175 | UCCJEA affidavit |
| 12.902(e) | 137 | Child support worksheet |
| 12.995(a) | 317 | Parenting plan |

### Scripts
```bash
# Phase 1: Form finder — what forms do I need?
python3 /home/hermes/wiki/scripts/form_finder.py --case <case-id> --county "<County>"

# Phase 2+3: Full auto-fill pipeline (supersedes form_filler.py)
/home/hermes/wiki/venv/bin/python3 /home/hermes/wiki/scripts/auto_fill.py divorce-with-children
# Supported: divorce-with-children, divorce-without-children, paternity-custody, domestic-violence, name-change
# Output: filled PDFs in /tmp/legal_clear_YYYYMMDD_HHMMSS/
```

### Crawling & Downloading Forms at Scale

The project has two form-acquisition strategies:

**1. Targeted download (auto_fill.py):** Forms are hosted at `flcourts-media.flcourts.gov/content/download/{ID}/file_pdf/{name}.pdf`. Download IDs are roughly sequential. Full download IDs in auto_fill.py. This works for known form IDs.

**2. Bulk crawl (fl_forms_crawler.py):** Crawler that opens 117 county/circuit/state sources via Camofox and harvests form links. **Current status: runs but yields 0 forms from county sites.** County/circuit court portals are JavaScript SPAs — form links are hidden behind expandable accordion sections and require interactive clicking to reveal. A simple link scraper gets nothing. See `references/crawler-status.md` for details and the v2 plan.

The crawler's CamofoxClient requires `sessionKey` in `POST /tabs` requests. The fix (committed): `__init__` accepts `session_key` param and includes `"sessionKey"` in the POST body alongside `userId` and `url`.

```bash
# Install dependency
/home/hermes/wiki/venv/bin/pip install httpx

# Run the crawl (runs but expects 0 results from county sites — see references/crawler-status.md)
cd /home/hermes/wiki/scripts
/home/hermes/wiki/venv/bin/python3 fl_forms_crawler.py crawl \
    --sources sources.json --out ../raw/forms/crawled 2>&1 | tee ../raw/forms/crawled/crawl.log

# Check progress
tail -f /home/hermes/wiki/raw/forms/crawled/crawl.log
```

### E-Filing
Filled PDFs uploaded to myflcourtaccess.com (Florida Courts E-Filing Portal).
User registers as "Self-Represented Litigant" and submits directly.

## Circuit Court Local Forms

10 of 20 circuits reachable via HTTP. 52 circuit-specific PDFs downloaded from
Circuits 5, 10, 11, and 19. Circuit 5 has the richest set: 20 unique local forms
including child support enforcement packets, unmarried parent petitions, pretrial
statements, and an AI-use-in-documents notice.

Catalog: `/home/hermes/wiki/raw/forms/circuit_forms_catalog.json`
Circuit 5 PDFs: `/home/hermes/wiki/raw/forms/circuits/circuit5/`

## Web Frontend

Dark-mode bento grid SPA at `/home/hermes/wiki/index.html`:
- 12 bento cards with full interactive decision tree
- County picker with circuit lookup (all 67 counties)
- Plain-English form explanations with required/optional badges
- Served via nginx on Tailscale IP

```bash
nginx -c /home/hermes/wiki/nginx.conf   # start (binds to 100.103.42.109:8088)
nginx -s quit                            # stop
```

Config: `/home/hermes/wiki/nginx.conf`

## County/Circuit Lookup

All 67 counties mapped to 20 circuits. Clerk websites and self-help URLs included.
Data source: `/home/hermes/wiki/raw/articles/florida-court-forms-dataset.json`

## Running Services

All served via nginx on Tailscale IP (100.103.42.109):

| Port | Service | Description |
|------|---------|-------------|
| 8088 | Legal Clear frontend | Dark-mode bento grid with decision tree |
| 8099 | File browser | Python-based file browser with PDF preview and markdown rendering |
| 8100 | Quartz wiki | Obsidian-like knowledge base — graph view, backlinks, full-text search |
| 8100/court-forms/ | Court Forms Directory v2 | Searchable/filterable browser for 697 Florida court forms with inline PDF preview. 551 downloadable PDFs across 41 counties + 92 statewide forms. Linked from `/entities/florida-court-forms-directory`. |

```bash
# Start all services
nginx -c /home/hermes/wiki/nginx.conf              # ports 8088 + 8100
python3 /home/hermes/wiki/fileserver.py &          # port 8099 (file browser)

# Rebuild Quartz after editing markdown
cd /home/hermes/wiki/quartz && npx quartz build
```

### Nginx Reload Pitfall

Do NOT use `nginx -s reload` — it reads the global `/etc/nginx/nginx.conf` and signals the wrong process, failing with "Operation not permitted." Always reload the user nginx with:

```bash
kill -HUP $(cat /tmp/legal-clear-nginx.pid)
```

The ACTIVE nginx config is `/home/hermes/wiki/nginx.conf`. The workspace copy at `/home/hermes/workspace/legal-clear/nginx.conf` is a git-tracked reference only — editing it alone won't affect the running server.

## Pitfalls

- **Don't use `delegate_task` subagents for batch county crawling** — subagents have a 10-minute timeout. County clerk sites are slow and Firecrawl scrapes take 2-5s each. For 50+ counties, use a background terminal process (`terminal(background=True, notify_on_complete=True)`) with a Python script that loops. The batch scraper at `forms-harvest/batch_scrape.py` + `forms-harvest/stage2_scrape.py` is designed for this.
- **Workflow preference: plan first, then execute fully** — after presenting and getting approval on a plan, go "full auto" — execute everything without asking for intermediate approval. Don't pause to confirm each step. The user expects you to push through errors, find workarounds, and deliver.

- **Never give legal advice.** Always include the disclaimer: "This is NOT legal advice. Forms and fees may change. Always verify with the official source."
- **DIY Florida is unreliable** — user has confirmed it's not being updated. Use the PDF pipeline instead.
- **Fees change** — warn the user to verify with the county clerk.
- **Eviction defense** — only 5 business days to respond. Stress urgency.
- **Domestic violence injunctions** — NO filing fee. Make this clear.
- **Probate/guardianship forms are county-specific** — marked "County-Specific" or "Probate-County" in the dataset.
- **PDF downloads need correct IDs** — not all form IDs map to valid download URLs. Test each one.
- **Camofox API requires `sessionKey`** — the crawler's `fl_forms_crawler.py` CamofoxClient sends `POST /tabs` with `{"userId", "sessionKey", "url"}`. If you get `"userId and sessionKey required"` errors, the client may be missing the `sessionKey` field. The fix (committed to GitHub): add `session_key` param to `CamofoxClient.__init__` and include `"sessionKey"` in the POST body.
- **County sites are JS SPAs — crawler gets 0 forms** — county/circuit court portals hide form links behind expandable accordion sections. A link scraper can't reach them. The Camofox crawler (`fl_forms_crawler.py`) runs but yields 0 results from these sites. **REPLACEMENT: Use Firecrawl for county sites** — it handles JS rendering, returns clean link arrays, and works on all clerk sites. The new pipeline is at `forms-harvest/` (see Forms Harvest Pipeline section). Use `forms-harvest/batch_scrape.py` (Stage 1: scrape homepages) then `forms-harvest/stage2_scrape.py` (Stage 2: extract PDFs). The old Camofox crawler is deprecated. See `references/crawler-status.md`. A cron reminder is set for June 12, 2026 to revisit this.
- **pip on Debian** — requires `python3.12-venv` package first, then create venv, then pip install pymupdf. Do NOT use `--break-system-packages`. The Hermes venv at `/home/hermes/.hermes/hermes-agent/venv/` has no pip — create a dedicated project venv.

## Forms Harvest Pipeline (NEW — for model fine-tuning)

The `forms-harvest/` directory in the GitHub repo contains a dedup-based, multi-tier form harvesting pipeline that produces a training corpus (`forms.jsonl`) for fine-tuning a model to map plain-English intents → correct Florida court forms.

### Architecture

```
legal-clear/forms-harvest/
├── models.py          # Form dataclass + JSONL serialization
├── dedup.py           # SQLite dedup index (SHA256-based)
├── utils.py           # Rate limiter, downloader, link resolver
├── registry.py        # Step 0: resolves 67 county clerk URLs → registry.json
├── tier1.py           # Phase 1: harvest statewide forms, generate triggers → forms.jsonl
├── tier2.py           # Phase 2: crawl county sites for local-only PDFs
├── batch_scrape.py    # Batch Firecrawl homepage scraper (Stage 1 of county crawl)
├── stage2_scrape.py   # Extract form links + download PDFs (Stage 2)
└── data/
    ├── forms.jsonl    # OUTPUT — 535+ training entries with trigger fields
    ├── registry.json  # 67-county routing table
    ├── forms.db       # SQLite dedup index
    └── downloads/     # Downloaded PDFs
```

### Tier 1 (Statewide) — Complete
Family Law 12.900-series, Small Claims 7.300-series, Civil 1.900-series. Mapped from `raw/articles/florida-court-forms-dataset.json` with 3-5 trigger variants per form.

### Tier 2 (County-Local) — Partial (17/62 counties)
Uses **Firecrawl** (NOT Camofox) to scrape county clerk sites. Firecrawl handles JS-rendered pages and returns clean link arrays — far more effective than the old Camofox crawler which got 0 results from SPA county sites.

**To resume county crawl:**
```bash
cd /home/hermes/workspace/legal-clear
/home/hermes/.hermes/hermes-agent/venv/bin/python forms-harvest/stage2_scrape.py
```

**Broken clerk URLs (5 counties, unreachable):**
Glades, Indian River, Putnam, Seminole, Wakulla — flagged in `registry.json`.

### JSONL Output Format
Each line maps a form to a plain-English trigger for fine-tuning:
```json
{"form_number":"12.901(b)(1)","title":"Petition for Dissolution...","category":"family",
 "jurisdiction_scope":"statewide","trigger":"divorce with minor children, self-represented filer",
 "file_hash":"0b380c42...","filing_target":"myflcourtaccess.com","flags":[]}
```

## Repository

GitHub: **https://github.com/joewpb/legal-clear** (public, joewpb)
Local clone: `/home/hermes/workspace/legal-clear/`

## Related Files

### GitHub repo: `/home/hermes/workspace/legal-clear/`
- `raw/articles/florida-court-forms-dataset.json` — complete dataset: cases, circuits, counties
- `raw/forms/` — 73 downloaded Supreme Court fillable PDFs + rules appendix PDFs
- `raw/forms/downloads.json` — form_id → flcourts-media.gov download URL mapping
- `raw/forms/full_catalog.json` — PDF field extraction for all forms
- `raw/forms/form_fields.json` — extracted field names/types
- `raw/forms/circuit_scan.json` — attempted circuit crawl (all URLs dead — use registry.json instead)
- `raw/forms/circuit_forms_catalog.json` — circuit form metadata
- `forms-harvest/` — **NEW** — dedup-based harvest pipeline (see section above)
- `entities/` — project documentation

### Wiki (legacy, served at Tailscale:8088, :8099, :8100): `/home/hermes/wiki/`
- `index.html` — dark-mode bento grid frontend
- `scripts/form_finder.py` — Phase 1: decision tree → form recommendations
- `scripts/auto_fill.py` — Phase 2+3: interview → fill PDFs → output filled forms
- `scripts/fl_forms_crawler.py` — DEPRECATED Camofox crawler (gets 0 results; use Firecrawl + forms-harvest/ instead)

### Skill references
- `references/pdf-autofill.md` — PDF field extraction and filling details
- `references/form-catalog.md` — complete forms catalog
- `references/crawler-status.md` — crawler history and v2 plan

---

## Architecture

### Inputs

### Outputs

### Dependencies
_None specified_

### Data Flow

```mermaid
flowchart LR
    subgraph Inputs
    end

    subgraph Processing
        P[legal-clear]
    end

    subgraph Outputs
    end

```


---

## Provenance

| Field | Value |
|-------|-------|
| Hermes Run ID | discovery |
| Payload Hash | 30f0b70648d0b4334fcfd4cccf38bac8aba2b11588a7768655b22130f95a73a7 |
| Source Path | /home/hermes/.hermes/skills/productivity/legal-clear |
| Published At | 2026-06-08T23:56:32Z |
| Kind | tool |
| Destination | new_repo |