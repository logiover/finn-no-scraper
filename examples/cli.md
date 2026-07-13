# Finn.no Scraper — Apify CLI examples

Run the hosted Actor **[logiover/finn-no-scraper](https://apify.com/logiover/finn-no-scraper)** from your terminal with the Apify CLI. Documentation only — the Actor runs on Apify.

## Install & log in

```bash
npm install -g apify-cli
apify login
```

## Apartments for sale in Oslo

```bash
apify call logiover/finn-no-scraper --input '{
  "category": "realestate/homes",
  "searchQuery": "3 soverom balkong",
  "location": "0.20061",
  "maxResults": 200
}'
```

## Used BMWs across Norway (car valuation)

```bash
apify call logiover/finn-no-scraper --input '{
  "category": "car/used",
  "searchQuery": "BMW",
  "maxResults": 500
}'
```

## Developer jobs in Trondheim

```bash
apify call logiover/finn-no-scraper --input '{
  "category": "job/fulltime",
  "searchQuery": "developer",
  "location": "0.20012",
  "maxResults": 100
}'
```

## Marketplace goods (BAP) — sofas

```bash
apify call logiover/finn-no-scraper --input '{
  "category": "bap/forsale",
  "searchQuery": "sofa",
  "maxResults": 200
}'
```

## Save the output to a local file

```bash
apify call logiover/finn-no-scraper \
  --input '{ "category": "realestate/homes", "location": "0.20007", "maxResults": 300 }' \
  --output-dataset > finn-listings.json
```

Docs: [Apify CLI reference](https://docs.apify.com/cli)

More: [README](../README.md) · [API / cURL](./api-curl.md) · [JavaScript](./javascript.md) · [Python](./python.md)
