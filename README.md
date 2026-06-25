[Google Ads Transparency Competitor Ad Intelligence At Scale](https://apify.com/alizarin_refrigerator-owner/google-ads-transparency-competitor-ad-intelligence-at-scale?fpr=data)

# Google Ads Transparency Scraper

Scrape Google Ads Transparency Center for competitor ad research. See ad copy, creatives, targeting, and spend estimates for any advertiser.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true,
  "advertiserUrl": "https://example.com"
}
```

### Run with real data

```
{
  "demoMode": false,
  "advertiserUrl": "https://example.com",
  "region": "US",
  "adFormat": "ALL",
  "platform": "ALL",
  "dateRange": "30_DAYS",
  "maxAds": 50,
  "includeCreatives": true
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `advertiserName` | string | - | No | Name of the advertiser/company to search for (e.g., 'Nike', 'Coca-Cola') |
| `advertiserUrl` | string | - | No | Direct URL to the advertiser's page on Google Ads Transparency Center |
| `searchQuery` | string | - | No | Search for ads containing specific keywords |
| `region` | string | `"US"` | No | Filter ads by region/country |
| `adFormat` | string | `"ALL"` | No | Filter by ad format type |
| `platform` | string | `"ALL"` | No | Filter by platform where ads were shown |
| `dateRange` | string | `"30_DAYS"` | No | How far back to look for ads |
| `maxAds` | integer | `50` | No | Maximum number of ads to scrape per advertiser |
| `includeCreatives` | boolean | `true` | No | Download and include ad images/videos |
| `demoMode` | boolean | `true` | No | Run with sample data (no API calls) |
| `webhookUrl` | string | - | No | Optional webhook URL to receive data as it's scraped |

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| Ad Scraped | Per ad scraped from Google Ads Transparency Center | $0.04 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**