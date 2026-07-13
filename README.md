# Finn.no Scraper — Norway Real Estate, Cars, Jobs & Marketplace Data (No API)

[![Apify Actor](https://img.shields.io/badge/Apify-Run%20Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/finn-no-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/finn-no-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/finn-no-scraper)
[![Classifieds](https://img.shields.io/badge/Category-Classifieds%20%26%20Marketplace-8B5CF6)](https://apify.com/logiover/finn-no-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/finn-no-scraper)

> ### ▶️ [**Run the Finn.no Scraper on Apify →**](https://apify.com/logiover/finn-no-scraper)
> Scrape Finn.no listings — real estate, used cars, jobs and marketplace — with price, m², GPS, agent/dealer details and photos. **No API key, no login.**

Extract listings from **Finn.no**, Norway's largest classified-ads marketplace — used by around **4 million Norwegians every month** (roughly 75% of the population). This **Finn.no scraper** turns any Finn.no search into a clean, structured dataset across four verticals: **real estate for sale, used cars, full-time jobs and second-hand marketplace items** — with **price, total price (Totalpris), monthly fee (Felleskostnader), living area in m², GPS coordinates, photos, agent / dealer details, mileage, ownership type** and more. Finn.no publishes tens of thousands of new listings every day, and this Actor returns them fast in structured JSON — **no browser hassle, no HTML parsing, no API key, no login, thousands of listings per run.**

It's four tools in one: a **Norwegian property dataset** for market analytics and comps, a **used-car pricing feed**, a **recruitment-intelligence source**, and a **marketplace price monitor** — plus every listing carries the **makelaar / dealer / employer** so a run doubles as a targeted Norwegian lead list.

> 📄 This repository is **documentation only** — no Actor source code. The Actor runs on the Apify platform — [**open it here**](https://apify.com/logiover/finn-no-scraper).

---

## 📚 Table of contents

- [Why this Finn.no scraper](#-why-this-finnno-scraper)
- [What can you scrape](#-what-can-you-scrape)
- [What you get](#-what-you-get--output-fields)
- [Use cases](#-use-cases)
- [Quick start (4 ways)](#-quick-start-4-ways)
- [Input reference](#-input-reference)
- [Output reference & sample JSON](#-output-reference)
- [Integrations & automation](#-integrations--automation)
- [Export formats](#-export-formats)
- [FAQ](#-frequently-asked-questions)
- [Related actors](#-related-actors-by-logiover)

## 🏆 Why this Finn.no scraper?

- **4 categories in one Actor** — real estate homes for sale, used cars, full-time jobs and marketplace goods (BAP).
- **Category-aware fields** — Totalpris & Felleskostnader for property, mileage & EV range for cars, positions & deadline for jobs, brand & seller type for marketplace.
- **Keyword search** — free-text `searchQuery` (e.g. `3 soverom balkong`, `BMW 3-serie`, `frontend developer`, `sofa`).
- **Region (fylke) targeting** — filter by Norwegian county, or leave blank to scrape all of Norway.
- **GPS on every listing** — latitude and longitude for mapping and geo-analysis.
- **Photos & agent/dealer data** — image URLs plus the makelaar, dealer or employer behind every listing.
- **Auto-paginate & de-dupe** — pages through the whole result set and de-dupes across pages.
- **No API key, no login** — only an Apify account is needed.
- **Export to JSON / CSV / Excel** and the full Apify REST API.

## 🔍 What can you scrape?

| Category | `category` value | Description |
|----------|------------------|-------------|
| 🏠 Real Estate | `realestate/homes` | Homes, apartments and cabins for sale |
| 🚗 Used Cars | `car/used` | Used vehicles across Norway |
| 💼 Jobs | `job/fulltime` | Full-time job postings |
| 🛋️ Marketplace | `bap/forsale` | Second-hand goods for sale (BAP) |

## 📦 What you get / output fields

One row per listing. Fields vary by category — real-estate rows carry property fields, car rows carry vehicle specs, etc.

**Common fields (all categories)**

| Field | Description |
|-------|-------------|
| `finnkode` | Unique Finn.no ad identifier |
| `url` | Public listing URL |
| `adType` | Listing category / vertical |
| `title` | Listing headline / job title |
| `location` | Location text (address, city or region) |
| `localAreaName` | Neighbourhood / local area name |
| `price` | Asking / suggested price (NOK) |
| `imageUrl` / `imageUrls` | Primary photo URL / all photo URLs (comma-separated) |
| `lat` / `lng` | GPS latitude / longitude |
| `scrapedAt` | Scrape timestamp (ISO 8601) |

**🏠 Real estate**

| Field | Description |
|-------|-------------|
| `totalPrice` | Total price incl. shared debt (**Totalpris**), NOK |
| `monthlyFee` | Monthly shared costs (**Felleskostnader**), NOK |
| `size` / `plotSize` | Living area / plot area in m² |
| `ownershipType` | Ownership type (Eier / Andel / Aksje) |
| `propertyType` | Property type (Leilighet / Enebolig / Rekkehus…) |
| `bedrooms` | Number of bedrooms |
| `viewingDate` | Scheduled viewing date(s) |
| `agent` / `agentLogoUrl` | Listing agent / broker name and logo URL |

**🚗 Cars**

| Field | Description |
|-------|-------------|
| `make` / `model` / `modelSpec` | Brand, model and detailed spec string |
| `year` / `mileage` | Model year / odometer in km |
| `fuelType` / `gearbox` | Fuel type · transmission |
| `drivingRange` | Electric driving range in km (EV / PHEV) |
| `dealerSegment` / `dealer` | Dealer segment · dealer / organisation name |
| `warranty` | Warranty duration |

**💼 Jobs**

| Field | Description |
|-------|-------------|
| `heading` | Full job-ad heading |
| `company` | Hiring company |
| `locations` | Comma-separated job locations |
| `noOfPositions` | Number of open positions |
| `publishedAt` / `deadline` | Publish / application-deadline timestamps (ISO 8601) |

**🛋️ Marketplace (BAP)**

| Field | Description |
|-------|-------------|
| `brand` | Product brand |
| `tradeType` | Trade type (e.g. Til salgs) |
| `sellerType` | Private or business seller |
| `publishedAt` | Listing timestamp (ISO 8601) |

## 💡 Use cases

- **Real-estate market research** — track prices and price-per-m² across Oslo, Bergen, Trondheim and every fylke; monitor Totalpris and Felleskostnader to compute true ownership cost and yield.
- **Car valuation & pricing** — build Norwegian used-car pricing tools with real market data; compare EV vs combustion pricing, range and dealer segments; track dealer inventory.
- **Recruitment intelligence** — analyse hiring trends, see which companies are recruiting and where, and benchmark roles by region.
- **Marketplace price monitoring** — track second-hand consumer-goods prices and brand presence.
- **Lead generation** — aggregate agent, broker, dealer and employer data by region or price band.
- **AI training data** — build labelled datasets of Norwegian-language listings, descriptions and prices.

## 🚀 Quick start (4 ways)

### 1. Apify Console (no code)

1. Open the Actor: **[apify.com/logiover/finn-no-scraper](https://apify.com/logiover/finn-no-scraper)**.
2. Click **Try for free**.
3. Pick a `category` (e.g. `realestate/homes`), add an optional `searchQuery` and/or `location`, set `maxResults`, and click **Start**.
4. Open the **Output** tab — one row per listing, ready to export.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/finn-no-scraper --input '{
  "category": "realestate/homes",
  "searchQuery": "3 soverom balkong",
  "location": "0.20061",
  "maxResults": 200
}'
```

### 3. API / cURL (run-sync, get dataset items)

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~finn-no-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "category": "car/used",
    "searchQuery": "BMW",
    "maxResults": 500
  }'
```

### 4. apify-client (JavaScript & Python)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/finn-no-scraper').call({
  category: 'job/fulltime',
  searchQuery: 'developer',
  location: '0.20012',
  maxResults: 100,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.dir(items, { depth: null });
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/finn-no-scraper").call(run_input={
    "category": "realestate/homes",
    "location": "0.20061",
    "maxResults": 200,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["finnkode"], item["title"], item.get("price"))
```

> More detailed, copy-pasteable snippets live in [`examples/`](./examples): [CLI](./examples/cli.md) · [API / cURL](./examples/api-curl.md) · [JavaScript](./examples/javascript.md) · [Python](./examples/python.md).

## 📥 Input reference

Pick a `category`. Everything else is optional — leave `location` and `searchQuery` blank to pull broad, recent listings for the category.

| Field | Type | Description |
|-------|------|-------------|
| `category` | string (dropdown) | `realestate/homes`, `car/used`, `job/fulltime` or `bap/forsale`. |
| `searchQuery` | string | Free-text search (e.g. `3 soverom oslo`, `BMW 3-serie`, `frontend developer`, `sofa`). Blank = no keyword filter. |
| `location` | string (dropdown) | Norwegian county (fylke) filter — Oslo, Vestland, Rogaland, Trøndelag, etc. Leave as **All Norway** to search the whole country. |
| `maxResults` | integer | Maximum listings to scrape. `0` = unlimited (the run stops after a few minutes and saves everything collected). Default `50`. |
| `proxyConfiguration` | object | Apify Proxy settings. `useApifyProxy: true` by default; residential is recommended for high-volume runs. |

> **Region IDs:** the `location` dropdown maps friendly county names (Oslo, Vestland, Rogaland…) to Finn.no's internal fylke IDs, so you can simply pick a county from the list. Leave it on **All Norway** to cover the whole country.

## 📤 Output reference

One row per listing. Trimmed **real-estate** sample:

```json
{
  "finnkode": "455808561",
  "url": "https://www.finn.no/realestate/homes/ad.html?finnkode=455808561",
  "adType": "realestate",
  "title": "Lys og gjennomgående 3-roms med solrik balkong",
  "location": "Jacob Aalls gate 3C, Oslo",
  "localAreaName": "Majorstuen",
  "price": 9450000,
  "totalPrice": 9744733,
  "monthlyFee": 5580,
  "size": 76,
  "ownershipType": "Eier (Selveier)",
  "propertyType": "Leilighet",
  "bedrooms": 2,
  "viewingDate": "22. mars 2026, 12:00",
  "agent": "PrivatMegleren Dyve & Partnere",
  "lat": 59.92552,
  "lng": 10.71305,
  "scrapedAt": "2026-07-06T15:43:06.025Z"
}
```

Trimmed **car** sample:

```json
{
  "finnkode": "455806676",
  "url": "https://www.finn.no/mobility/item/455806676",
  "adType": "car/used",
  "title": "BMW i5",
  "location": "Fredrikstad",
  "price": 728500,
  "make": "BMW",
  "model": "i5",
  "modelSpec": "xDrive40, Fully Ch, M-Sport Pro, Pano",
  "year": 2025,
  "mileage": 9900,
  "fuelType": "El",
  "gearbox": "Automat",
  "drivingRange": 513,
  "dealerSegment": "Merkeforhandler",
  "dealer": "Sulland Fredrikstad BMW",
  "warranty": "56 mnd",
  "lat": 59.24063,
  "lng": 10.98364,
  "scrapedAt": "2026-07-06T15:43:41.399Z"
}
```

## 🔌 Integrations & automation

- **Schedules** — run on a [schedule](https://docs.apify.com/platform/schedules) to track the Norwegian property, car, job or marketplace market daily or weekly.
- **Webhooks** — trigger downstream systems on run completion via [Apify webhooks](https://docs.apify.com/platform/integrations/webhooks).
- **Google Sheets / database / BI tools / S3** — push listings to your stack through Apify's [integrations](https://docs.apify.com/platform/integrations).
- **Zapier / Make / n8n / Pipedream** — build automated listing-alert and market-tracking pipelines.
- **REST API** — read results live from the [dataset API](https://docs.apify.com/api/v2).

## 📦 Export formats

Every run writes to an Apify dataset that exports in one click to:

- **JSON**
- **JSONL** (newline-delimited)
- **CSV**
- **Excel (XLSX)**
- **XML**
- **HTML table** / **RSS**

One listing = one row. Export from the Console or pull any format via the API.

## ❓ Frequently Asked Questions

### How do I scrape Finn.no listings?
Pick a `category` (real estate, cars, jobs or marketplace), optionally add a `searchQuery` and a `location`, and run the Actor. It paginates the search and returns one clean JSON row per listing — with price, m², GPS, photos and agent/dealer details — no code to maintain.

### Does Finn.no have a public API — is this an API alternative?
Finn.no has no official public listings API. This Actor is an unofficial **Finn.no API alternative** that returns clean structured records for real estate, cars, jobs and marketplace items, ready to export or pull from the Apify API — **no API key required**.

### Can I scrape Finn.no without login or an API key?
Yes. The scraper reads public listing data only, so no Finn.no account, login or API key is required — only an Apify account.

### How do I scrape Finn.no listings for a specific Norwegian region?
Pick a county from the `location` dropdown (Oslo, Vestland, Rogaland, Trøndelag…) and the scraper returns only listings from that fylke. Leave it on **All Norway** for the whole country.

### What is Totalpris?
Total price including any shared debt (fellesgjeld) in co-operative housing — the true cost to the buyer, mandatory in Norwegian property listings. Returned in the `totalPrice` field.

### What is Felleskostnader / monthly fee?
Monthly shared building costs for co-operative (Andel) or share (Aksje) apartments — maintenance, insurance and sometimes heating. Critical for total-ownership-cost calculations. Returned in `monthlyFee`.

### What do Eier / Andel / Aksje mean?
Norwegian property ownership types. **Eier (Selveier)** = freehold; **Andel** = co-operative share (Borettslag); **Aksje** = share in a housing company. Andel and Aksje properties carry shared debt and monthly fees.

### What does dealerSegment mean for cars, and what is drivingRange?
`dealerSegment` distinguishes an authorised brand dealer (Merkeforhandler), a used-car dealer (Forhandler) and a private seller (Privat). `drivingRange` is the rated range in kilometres for electric and plug-in hybrid vehicles.

### How do I export Finn.no data to CSV or JSON?
Every run saves results to an Apify dataset you can download as **CSV, JSON, Excel or XML**, or pull via the Apify API — easy bulk export for spreadsheets or analysis.

### How much data can I get?
Finn.no holds well over a million active listings with tens of thousands added daily, so you can scrape thousands per run. Narrow with `searchQuery` and `location`, and raise `maxResults` (or set `0` for unlimited) to go deeper.

### Is scraping Finn.no legal?
The Actor collects only publicly available listing data. You are responsible for using it in line with Finn.no's terms and applicable laws such as **GDPR**.

## 🔗 Related actors by logiover

Building a cross-market classifieds dataset? Pair Finn.no with the rest of the marketplace suite:

| Region | Actor |
|---|---|
| 🇸🇪 Sweden | [Blocket.se Scraper](https://apify.com/logiover/blocket-se-scraper) |
| 🇩🇰 Denmark | [DBA.dk Scraper](https://apify.com/logiover/dba-dk-scraper) |
| 🇫🇷 France | [Leboncoin Scraper](https://apify.com/logiover/leboncoin-scraper) |

👉 Browse all **[logiover actors on Apify Store](https://apify.com/logiover)** — 180+ scrapers across real estate, jobs, crypto, social media & B2B data.

---

## 📄 Documentation only

This repository contains **documentation only** — no Actor source code. The Actor runs on the Apify platform.

▶️ **Run it:** **[apify.com/logiover/finn-no-scraper](https://apify.com/logiover/finn-no-scraper)**

Licensed under the [MIT License](./LICENSE) · © 2026 logiover. Not affiliated with, endorsed by, or sponsored by Finn.no or Schibsted. "Finn.no" is a trademark of its respective owner and is used here for descriptive purposes only.
