# Crawler Sources Generator

Generates `sources.json` for `fl_forms_crawler.py` from the existing dataset.

```python
import json
from pathlib import Path

dataset_path = Path("/home/hermes/wiki/raw/articles/florida-court-forms-dataset.json")
with open(dataset_path) as f:
    data = json.load(f)

sources = []

# State-level: centralized sources
for name, src in data.get("centralized_sources", {}).items():
    url = src.get("url", "")
    if url:
        sources.append({"county": "STATE", "entry_urls": [url]})

# County-level: each county's clerk + forms URLs
counties = data.get("counties", [])
for c in counties:
    urls = []
    for key in ("clerk_url", "forms_url"):
        u = c.get(key, "")
        if u:
            urls.append(u)
    if urls:
        sources.append({
            "county": c.get("county", "Unknown"),
            "entry_urls": list(set(urls))
        })

# Add circuits
circuits = data.get("circuits", [])
for circ in circuits:
    if isinstance(circ, dict):
        for key in ("self_help_url", "url"):
            u = circ.get(key, "")
            if u:
                sources.append({
                    "county": f"CIRCUIT_{circ.get('circuit', '?')}",
                    "entry_urls": [u]
                })

Path("/home/hermes/wiki/scripts/sources.json").write_text(
    json.dumps(sources, indent=2)
)
print(f"Wrote {len(sources)} sources")
```
