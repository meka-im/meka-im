<p align="center">
  <a href="https://meka.im">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/meka-hero-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/meka-hero-light.svg">
      <img src="./assets/meka-hero-dark.svg" alt="MEKA — Exoskeleton for AI Agents" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://meka.im"><strong>Website</strong></a> ·
  <a href="https://meka.im/tools">Free Tools</a> ·
  <a href="https://meka.im/apis">API Catalog</a> ·
  <a href="https://apify.com/meka.im">Apify Store</a> ·
  <a href="https://meka.im/n8n">n8n Workflows</a> ·
  <a href="https://meka.im/status">Status</a> ·
  <a href="https://meka.im/brand">Brand Kit</a>
</p>

---

### Open Source (MIT)

| Project | Description | Links |
| --- | --- | --- |
| [**google-trends-for-agent**](https://github.com/meka-im/google-trends-for-agent) | Open-source `pytrends` alternative for AI agents, CLI & MCP — calibrated daily search volume via 59 Google Ads anchors. | [GitHub](https://github.com/meka-im/google-trends-for-agent) · [Apify Actor](https://apify.com/meka.im/google-trends-for-agent) · [Guide](https://meka.im/google-trends-for-agent) |
| [**linkedin-jobs-scraper-examples**](https://github.com/meka-im/linkedin-jobs-scraper-examples) | Daily n8n job monitor templates with Google Sheets sync, deduplication, and first-seen history. | [GitHub](https://github.com/meka-im/linkedin-jobs-scraper-examples) · [n8n](https://meka.im/n8n) |

---

### Public Web Data APIs · 16 Live Apify Actors

| Domain | Actors |
| --- | --- |
| **LinkedIn** | [Jobs](https://apify.com/meka.im/linkedin-jobs-scraper) · [Companies](https://apify.com/meka.im/linkedin-company-scraper) · [Public Posts](https://apify.com/meka.im/linkedin-public-post-scraper) · [Profile Finder](https://apify.com/meka.im/linkedin-profile-candidate-finder) |
| **Local & Leads** | [Google Maps Business](https://apify.com/meka.im/google-maps-business-scraper) · [Google Maps Reviews](https://apify.com/meka.im/google-maps-reviews-scraper) · [Website Email Finder](https://apify.com/meka.im/website-email-finder) |
| **Market, Ads & Travel** | [Similarweb](https://apify.com/meka.im/similarweb-scraper) · [Google Ads Transparency](https://apify.com/meka.im/google-ads-transparency-scraper) · [LinkedIn Ads Library](https://apify.com/meka.im/linkedin-ads-library-scraper) · [Airbnb](https://apify.com/meka.im/airbnb-scraper) |
| **Creators & Content** | [YouTube Channels](https://apify.com/meka.im/youtube-channel-scraper) · [TikTok Comments](https://apify.com/meka.im/tiktok-comments-scraper) · [OnlyFans Profiles](https://apify.com/meka.im/onlyfans-scraper) · [Pinterest](https://apify.com/meka.im/pinterest-scraper) |
| **Trends (MIT)** | [Google Trends for AI Agents](https://apify.com/meka.im/google-trends-for-agent) |

---

### Quickstart

```bash
# Open-source MIT CLI / MCP (no API key required)
npx google-trends-for-agent "ai agents" --calibrated
```

```bash
# Run any MEKA Actor synchronously and get structured Dataset JSON
curl -X POST "https://api.apify.com/v2/acts/meka.im~similarweb-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"domains": ["1password.com"]}'
```

<p align="center">
  <sub>Built by <a href="https://meka.im">MEKA</a> · <a href="mailto:im@meka.im">im@meka.im</a></sub>
</p>
