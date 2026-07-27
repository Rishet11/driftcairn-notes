# Firecrawl CLI: Practical Capability Brief

**Version**: 1.19.21 | **Auth**: API key via env var `FIRECRAWL_API_KEY` or `--api-key` flag

## Exact Command Syntax

### Scrape one or multiple URLs
```bash
firecrawl scrape https://example.com
firecrawl scrape https://url1.com https://url2.com https://url3.com  # Concurrent
firecrawl scrape https://example.com --format markdown --json -o output.json
firecrawl scrape https://example.com --format markdown,links,images
```

### Search the web
```bash
firecrawl search "query terms" --limit 10
firecrawl search "query terms" --scrape --scrape-formats markdown  # Scrape results
firecrawl search "query terms" --limit 50 --json -o results.json
firecrawl search "query terms" --location "Germany" --country DE  # Geo-targeted
```

### Map a site's URLs (no scraping)
```bash
firecrawl map https://example.com
firecrawl map https://example.com --limit 100 --json
firecrawl map https://example.com --sitemap only  # Use sitemap only
```

### Crawl entire site (follows links from start URL)
```bash
firecrawl crawl https://example.com --limit 500
firecrawl crawl https://example.com --limit 50 --max-depth 2
firecrawl crawl https://example.com --wait  # Block until complete
```

### Extract structured JSON (5 fields from one or multiple pages)
```bash
firecrawl scrape https://example.com \
  --format json \
  --schema '{"type":"object","properties":{"title":{"type":"string"},"price":{"type":"number"},"rating":{"type":"string"},"availability":{"type":"boolean"},"url":{"type":"string"}}}'

# For 20 pages, use batch scrape (multiple URLs):
firecrawl scrape url1.com url2.com ... url20.com --format json --schema '{...}'
```

### Batch operations (async, concurrent)
```bash
# Create batch (returns job ID, runs async):
firecrawl scrape url1.com url2.com url3.com ... url100.com --wait

# With custom concurrency:
firecrawl scrape url1.com url2.com ... --json
# Batch returns: status, total, completed, creditsUsed, expiresAt, data[]
```

### Output formatting
```bash
--format markdown              # Default; single format returns raw
--format markdown,links,images # Multiple formats return JSON
--json                         # Force JSON output even for single format
--pretty                       # Pretty-print JSON
-o output.json                 # Write to file instead of stdout
```

## Credit Costs (Confirmed)

| Operation | Cost | Notes |
|-----------|------|-------|
| **Scrape** | 1 credit/page | One URL = 1 credit. Batch scrape charged per page. |
| **Search** | 2 credits/10 results | Rounded up (11 results = 4 credits). Only base search. |
| **Map** | 1 credit/call | List URLs without scraping. |
| **Crawl** | 1 credit/page | Per page encountered; add per-page scrape costs if extracting. |
| **Interact** | 2 credits/minute | Browser session pricing. |
| **JSON mode** | +4 credits/page | Base scrape (1) + JSON extraction (4) = 5 total. |
| **Enhanced proxy** | +4 credits/page | For sites with anti-bot. Auto-retry mode charges only on success. |

**Free Plan**: 1,000 credits/month. Agent has separate quota: 5 free runs/day.

## Rate Limits (Free Plan)

- **Scrape/Map**: 10 requests/min
- **Crawl**: 1 request/min
- **Search**: 5 requests/min
- **Agent**: 10 requests/min
- **Concurrency**: 1-2 parallel jobs (plan-dependent)

Hitting limits returns HTTP 429; use exponential backoff.

## Cheapest Option for Each Use Case

| Task | Method | Why |
|------|--------|-----|
| **(i) Find all companies matching description** | `search --limit N` | 2 credits per 10 results. No scraping = minimal cost. If you need extra company data from each result, use `search --scrape --scrape-formats markdown` (adds 1 credit/result). |
| **(ii) Read one page's visible text** | `scrape URL --format markdown` | 1 credit, returns clean markdown. Use `--only-main-content` to exclude headers/footers. |
| **(iii) Extract same 5 fields from 20 pages** | Batch: `scrape url1 url2 ... url20 --format json --schema {...}` | 20 URLs × 1 credit base + 4 for JSON = 100 credits. Cheaper than agent (variable cost). Concurrent execution within free plan concurrency limit. |

## Key Flags & Features

### Useful scrape flags
- `--only-main-content`: Strip headers, footers, sidebars
- `--schema <json>` or `--schema-file <path>`: Define structure for extraction
- `--screenshot` / `--full-page-screenshot`: Capture visual
- `--wait-for <ms>`: Wait before scraping (SPA rendering)
- `--country <code>`: Geo-proxied requests (e.g., `US`, `DE`, `BR`)
- `--languages <codes>`: Specify scraping language (e.g., `en,es`)
- `--redact-pii`: Strip sensitive data

### Parse local files (no web request)
```bash
firecrawl parse ./report.pdf --format markdown,links,json
# Supports: PDF, DOCX, HTML, XLS, ODT, RTF. Max 50 MB.
# No credits consumed (local only).
```

### View credits and auth status
```bash
firecrawl --status
# Shows: API version, auth status, concurrency limit, remaining credits, cache location
```

## Critical Notes

1. **Batch scrape is async**: Returns job ID immediately; use `--wait` to block until complete, or poll the status URL.
2. **Multiple formats = JSON response**: `--format markdown,links` returns `{markdown: "...", links: [...]}` as JSON automatically.
3. **Cache by default**: Firecrawl caches pages for 2 days. Use `--max-age 0` to force fresh scrape.
4. **Concurrency is shared**: Parallel URLs in a batch or multiple CLI calls compete for your plan's browser limit (1-2 free, higher on paid).
5. **Search + scrape is expensive**: `search --scrape` adds 1 credit per result on top of the 2-credit search base.
6. **Agent is variable cost**: Dynamic pricing; 5 free daily runs, then usage-based. Use `spark-1-mini` (cheaper) vs `spark-1-pro` (higher accuracy).

## Auth & Initialization

```bash
# Authenticate (stores credentials locally):
firecrawl login

# Or set env var:
export FIRECRAWL_API_KEY="fc-YOUR-API-KEY"
firecrawl --status
```

Credentials stored in `~/.firecrawl/config.json` (gitignored).

## Output Cache

Scrape results cached in `.firecrawl/` directory (add to `.gitignore`). Reuse cache with `--max-age` to avoid re-scraping.
