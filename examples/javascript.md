# Finn.no Scraper — JavaScript (apify-client) examples

Call the hosted Actor **[logiover/finn-no-scraper](https://apify.com/logiover/finn-no-scraper)** from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). Documentation only — the Actor runs on Apify.

## Install

```bash
npm install apify-client
```

## Scrape apartments and read listings

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/finn-no-scraper').call({
  category: 'realestate/homes',
  location: '0.20061', // Oslo
  maxResults: 200,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const l of items) {
  console.log(l.finnkode, l.title, l.price, `${l.size ?? '?'} m²`);
}
```

## Used-car pricing feed (price vs mileage vs year)

```javascript
const run = await client.actor('logiover/finn-no-scraper').call({
  category: 'car/used',
  searchQuery: 'BMW',
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

const rows = items.map((c) => ({
  model: c.modelSpec ?? c.model,
  year: c.year,
  mileage: c.mileage,
  price: c.price,
  fuel: c.fuelType,
  dealer: c.dealer,
}));

console.table(rows.slice(0, 20));
```

## Build a makelaar / dealer lead list

```javascript
const run = await client.actor('logiover/finn-no-scraper').call({
  category: 'realestate/homes',
  location: '0.20007', // Bergen
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

const agents = [...new Set(items.map((l) => l.agent).filter(Boolean))];
console.log(`${agents.length} unique estate agents`);
```

## Export to Excel

```javascript
import { writeFileSync } from 'node:fs';

const buffer = await client.dataset(run.defaultDatasetId).downloadItems('xlsx');
writeFileSync('finn-listings.xlsx', buffer);
```

Docs: [apify-client JS](https://docs.apify.com/api/client/js/)

More: [README](../README.md) · [CLI](./cli.md) · [API / cURL](./api-curl.md) · [Python](./python.md)
