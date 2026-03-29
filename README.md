# Lead Enrichment Actor

A lead enrichment pipeline built with Crawlee and deployed on Apify. Queries 5 sources in parallel with timeout budgets and confidence-weighted scoring.

## Sources

- **Blog activity** (CheerioCrawler): Scrapes /blog, /news, /updates for post dates and recency
- **Company page** (CheerioCrawler): Scans homepage and /about for social links, pricing, careers, GitHub
- **Funding** (Actor chaining): Calls Crunchbase scraper via Actor.call() for funding data
- **Team size** (CheerioCrawler): Scrapes /about and /team for employee counts
- **Hiring signals** (CheerioCrawler): Scrapes /careers and /jobs for open roles

## Usage

```bash
apify create lead-enrichment-actor -t ts_empty
cd lead-enrichment-actor
npm install crawlee
apify push
apify call lead-enrichment-actor --input-file=domains.json
```

Input format (`domains.json`):
```json
{
  "domains": ["stripe.com", "linear.app", "vercel.com"],
  "timeoutPerSourceSecs": 120
}
```

## Output

Each domain produces a scored result with:
- `domain`: the input domain
- `score`: 0-100 weighted score
- `confidence`: 0-1 data completeness metric
- `tier`: "hot" (70+), "warm" (40+), or "cold" (<40)
- `enrichedData`: raw data from each source
