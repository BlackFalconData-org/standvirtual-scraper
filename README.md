# Standvirtual Scraper [Just 💰$0.03/1K]

Extract structured data from [standvirtual.com](https://standvirtual.com) — Collect car listings from Standvirtual in Portugal with the asking price and seller location. Compare mileage across dealers or track new listings and price changes over time. Add vehicle specifications and photos for a closer look at each car.

**[Standvirtual Scraper [Just 💰$0.03/1K] on Apify →](https://apify.com/blackfalcondata/standvirtual-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword. Filter by fuel type, ✨ condition, description format, and more.

**Detail enrichment** — Fetch full descriptions, contact information for each car.

**Incremental mode** — Only get new or changed cars since your last run. Content hash per car — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run duplicate detection across runs. Build audit trails of how cars evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per ${NOUN} to control output size and cost.

**Result cap** — Stop after N cars. Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every car returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured cars from standvirtual.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor cars, track trends, and analyze market dynamics with structured, deduplicated data from standvirtual.com.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired ${NOUNS}. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Lead generation**
Extract contact details alongside ${NOUNS} to build targeted outreach lists for sales teams, partnerships, or B2B prospecting.

**AI / LLM training data**
Structured JSON per car is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "VW Golf",
  "maxResults": 50,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Enter a make or a make and model, such as VW Golf. For several searches, enter a JSON array such as ["VW Golf", "Tesla Model 3"]. The Make field takes precedence. |
| `startUrls` | array | `[]` | Paste Standvirtual car search URLs such as https://www.standvirtual.com/carros/bmw. Each search starts at page one. These URLs replace the query and all filters below. Individual ads are unsupported. |
| `maxResults` | integer | `100` | Maximum total results (0 = unlimited). |
| `make` | string | — | Enter a make such as BMW or Mercedes-Benz. This replaces the make and model searches above. |
| `model` | string | — | Enter the model as shown on Standvirtual, such as Golf. Requires Make. |
| `priceFrom` | integer | — | Lowest asking price in euros. |
| `priceTo` | integer | — | Highest asking price in euros. |
| `yearFrom` | integer | — | First registration year, for example 2019. |
| `yearTo` | integer | — | Last registration year to include, for example 2024. |
| `mileageTo` | integer | — | Maximum odometer reading in kilometres. |
| `fuelType` | enum | `"any"` | Select a fuel or power source. |
| `condition` | enum | `"any"` | Choose new cars, used cars or both. |
| `dealersOnly` | boolean | `false` | Include only professional sellers. |
| `includeDetails` | boolean | `false` | Fetch full listing details. |
| `enrichEmails` | boolean | `false` | Enables paid listing details and extracts public email addresses from the description. Checks the linked dealer website for public contact addresses when available. |
| `descriptionMaxLength` | integer | `0` | Truncate description to N chars. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. `all` keeps every variant; `text` / `html` / `markdown` drop the others. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Track new and changed listings across runs. The search and vehicle filters determine the default state key. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip listings whose content matches an expired listing from a prior run (cross-run duplicate detection). |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also emit listings whose content has not changed since the last run. |
| `emitExpired` | boolean | `false` | When incremental mode is on, also emit listings that were seen before but are no longer found. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED listings. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every car returns the same 74-field schema. Missing values are `null` — never omitted.

- `id`
- `title`
- `url`
- `createdAt`
- `shortDescription`
- `location`
- `city`
- `region`
- `make`
- `model`
- `version`
- `origin`
- `year`
- `engineCode`
- `fuel`
- `gearbox`
- `mileageKm`
- `engineCapacityCm3`
- `enginePower`
- `price`
- `currency`
- `priceIsGross`
- `priceEvaluation`
- `priceDropPercent`
- `sellerType`
- `dealerName`
- `dealerWebsite`
- `thumbnail`
- `badges`
- `isPremiumTopAd`
- `isHighlighted`
- `isPromoted`
- `position`
- `page`
- `totalResults`
- `searchUrl`
- `listingId`
- `listingKey`
- `subtitle`
- `entityName`
- `category`
- `subcategory`
- `description`
- `descriptionText`
- `descriptionHtml`
- `descriptionMarkdown`
- `priceText`
- `priceValue`
- `priceCurrency`
- `listingType`
- `publishedAt`
- `publishedAge`
- `validThrough`
- `portalUrl`
- `contentHash`
- `imageUrl`
- `galleryUrls`
- `sellerName`
- `sellerUrl`
- `sellerWebsite`
- `contactEmail`
- `contactPhone`
- `extractedEmails`
- `extractedPhones`
- `extractedUrls`
- `socialProfiles`
- `attributes`
- `condition`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`
- `changeType`

---

## Sample output

One object per car. Here is a real example from a production run:

```json
{
  "id": "8097767284",
  "title": "VW Golf 1.5 eHybrid OPF DSG GTE",
  "url": "https://www.standvirtual.com/carros/anuncio/vw-golf-ver-1-5-ehybrid-opf-dsg-gte-ID8Q1pbK.html",
  "createdAt": "2026-12-10T21:33:19Z",
  "shortDescription": null,
  "location": "Espinho, Aveiro",
  "city": "Espinho",
  "region": "Aveiro",
  "make": "VW",
  "model": "Golf",
  "version": "1.5 eHybrid OPF DSG GTE",
  "origin": "Importado"
}
```

*Truncated — full records contain 74 fields. See Output fields for the complete schema.*

**[Try Standvirtual Scraper [Just 💰$0.03/1K] now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/standvirtual-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.00105 |
| Car listing | $0.00003 |
| Vehicle details | $0.00002 |
| Listing checked | $0.00001 |

See the [actor on Apify](https://apify.com/blackfalcondata/standvirtual-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape standvirtual.com?**
Use this actor on Apify to extract structured data from standvirtual.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get standvirtual.com data as JSON, CSV, or Excel?**
The actor writes each car to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape standvirtual.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check standvirtual.com's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for ${NOUNS} extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each car gets a content hash. On subsequent runs, only new or changed cars are emitted — saving time, compute, and storage. Expired cars can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Bilbasen Scraper](https://apify.com/blackfalcondata/bilbasen-scraper?fpr=1h3gvi) — Denmark's largest car marketplace
- [LeBonCoin Car Scraper](https://apify.com/blackfalcondata/leboncoin-car-scraper?fpr=1h3gvi) — France's LeBonCoin car listings with make, model and vehicle specs
- [mobile.de Scraper](https://apify.com/blackfalcondata/mobile-de-scraper?fpr=1h3gvi) — Germany's largest car marketplace

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Standvirtual Scraper [Just 💰$0.03/1K]](https://apify.com/blackfalcondata/standvirtual-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 12*
