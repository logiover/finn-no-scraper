# Finn.no Scraper — API / cURL examples

Call the hosted Actor **[logiover/finn-no-scraper](https://apify.com/logiover/finn-no-scraper)** over the Apify REST API. Documentation only — the Actor runs on Apify. Replace `YOUR_APIFY_TOKEN` with your token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations).

## Run synchronously and get dataset items in one call

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~finn-no-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "category": "realestate/homes",
    "location": "0.20061",
    "maxResults": 200
  }'
```

## Used cars across Norway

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

## Get Excel (XLSX) directly

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~finn-no-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=xlsx" \
  -H "Content-Type: application/json" \
  -d '{ "category": "job/fulltime", "searchQuery": "developer", "maxResults": 300 }' \
  -o finn-jobs.xlsx
```

## Start an async run (unlimited, large category)

```bash
# 1) start
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~finn-no-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "category": "realestate/homes", "maxResults": 0 }'

# 2) poll the run
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"

# 3) fetch the dataset when SUCCEEDED
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=csv" -o finn-listings.csv
```

Docs: [Apify API reference](https://docs.apify.com/api/v2) · [run-sync-get-dataset-items](https://docs.apify.com/api/v2/act-run-sync-get-dataset-items-post)

More: [README](../README.md) · [CLI](./cli.md) · [JavaScript](./javascript.md) · [Python](./python.md)
