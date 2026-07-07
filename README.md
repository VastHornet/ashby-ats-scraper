[Ashby Ats Scraper](https://apify.com/maverickpoint/ashby-ats-scraper?fpr=data)

The most intelligent Ashby job scraper on Apify. Extract **enriched, classified data** with structured compensation (salary + equity + bonus), skills extraction, change tracking, and hiring analytics.

**No API key needed.** Ashby job board data is publicly accessible.

## Why Ashby?

Ashby powers the career pages of the fastest-growing tech companies: **Notion, Linear, Ramp, Plaid, Vercel, Supabase, PostHog, OpenSea**, and more. These are the companies VCs, recruiters, and competitive intelligence teams care about most.

## What makes this different?

| Feature | Other Scrapers | This Scraper |
| --- | --- | --- |
| Job extraction | Yes | Yes |
| Structured compensation (salary+equity+bonus) | No | **Multi-tier breakdown** |
| Skills extraction (required vs preferred) | No | **500-term taxonomy** |
| Seniority classification | No | **intern to c-level** |
| Job category standardization | No | **13 categories** |
| Work mode detection | No | **Native workplaceType + isRemote** |
| Employment type | No | **FullTime/PartTime/Contract/Intern** |
| Secondary locations | No | **Multi-location support** |
| Structured address (city/region/country) | No | **Parsed postal address** |
| Change detection between runs | No | **new/updated/removed** |
| Per-company hiring analytics | No | **department/skill/salary breakdowns** |

## Output example

```
{
  "jobId": "abc123-def456-789",
  "title": "Senior Backend Engineer",
  "company": "notion",
  "department": "Engineering",
  "team": "Infrastructure",
  "employmentType": "FullTime",
  "location": "San Francisco, California",
  "secondaryLocations": ["New York, NY", "Remote - US"],
  "addressCity": "San Francisco",
  "addressRegion": "California",
  "addressCountry": "United States",
  "isRemote": false,
  "workplaceType": "Hybrid",
  "jobUrl": "https://jobs.ashbyhq.com/notion/abc123",
  "applyUrl": "https://jobs.ashbyhq.com/notion/abc123/application",
  "publishedAt": "2026-03-15T10:00:00.000Z",
  "payRanges": [
    { "title": "Salary", "type": "Salary", "minValue": 180000, "maxValue": 240000, "currency": "USD", "interval": "yearly" },
    { "title": "Equity", "type": "Equity", "minValue": 50000, "maxValue": 100000, "currency": "USD", "interval": "yearly" }
  ],
  "seniority": "senior",
  "category": "engineering",
  "workMode": "Hybrid",
  "skills": {
    "required": ["Python", "PostgreSQL", "AWS", "Docker"],
    "preferred": ["Kubernetes", "Terraform"],
    "yearsExperience": "5+"
  },
  "scrapedAt": "2026-04-01T12:00:00.000Z",
  "source": "ashby"
}
```

## How to use

```
{
  "boardTokens": ["notion", "ramp", "linear", "plaid"],
  "enableClassification": true,
  "enableSkillsExtraction": true,
  "includeAnalytics": true
}
```

## Pricing

**Pay Per Result: $2 per 1,000 jobs** ($0.002 per job).

Use `enableChangeDetection` + `deltaOnly` on scheduled runs to cut costs by 85-95%.

## Related scrapers

Part of our ATS job scraper suite:

- **[Greenhouse ATS Job Scraper Pro](https://apify.com/maverickpoint/greenhouse-ats-scraper)** — 7,500+ companies (Airbnb, Stripe, Figma)
- **[Lever ATS Job Scraper Pro](https://apify.com/maverickpoint/lever-ats-scraper)** — Spotify, Palantir, Outreach

## Feedback

Found a bug or feature request? Open an issue on the **Issues** tab.