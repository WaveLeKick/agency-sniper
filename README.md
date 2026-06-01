[Agency Sniper](https://apify.com/alizarin_refrigerator-owner/agency-sniper?fpr=data)

# Agency Sniper - Discover Marketing Agency Clients

Reverse prospecting tool that discovers marketing agency clients by crawling their website and searching Google. Find who an agency works with, then use God Mode to enrich those leads.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Your Firecrawl API key for website crawling

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true,
  "agencyName": "WebFX",
  "agencyDomain": "webfx.com"
}
```

### Run with real data

```
{
  "demoMode": false,
  "agencyName": "WebFX",
  "agencyDomain": "webfx.com",
  "maxClients": 25,
  "searchGoogle": true,
  "crawlWebsite": true,
  "firecrawlApiKey": "YOUR_API_KEY_HERE",
  "anthropicApiKey": "YOUR_API_KEY_HERE"
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `agencyName` | string | - | Yes* | The name of the marketing agency to investigate |
| `agencyDomain` | string | - | Yes* | The agency's website domain (e.g., webfx.com) |
| `maxClients` | integer | `25` | No | Maximum number of client companies to discover |
| `searchGoogle` | boolean | `true` | No | Search Google for agency client mentions (uses SERP credits) |
| `crawlWebsite` | boolean | `true` | No | Crawl agency website for client pages (/clients, /portfolio, /work, /case-studies) |
| `firecrawlApiKey` | string | - | Yes* | Your Firecrawl API key for website crawling |
| `anthropicApiKey` | string | - | Yes* | Your Anthropic API key for AI extraction |
| `demoMode` | boolean | `true` | No | Run in demo mode with sample data (no API calls) |

*Required when Demo Mode is off.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**