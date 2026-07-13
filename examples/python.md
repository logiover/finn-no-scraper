# Finn.no Scraper — Python (apify-client) examples

Call the hosted Actor **[logiover/finn-no-scraper](https://apify.com/logiover/finn-no-scraper)** from Python with the official [`apify-client`](https://pypi.org/project/apify-client/). Documentation only — the Actor runs on Apify.

## Install

```bash
pip install apify-client
```

## Scrape apartments and read listings

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/finn-no-scraper").call(run_input={
    "category": "realestate/homes",
    "location": "0.20061",  # Oslo
    "maxResults": 200,
})

for l in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(l["finnkode"], l["title"], l.get("price"), f"{l.get('size', '?')} m2")
```

## Used-car pricing dataset (pandas)

```python
import pandas as pd

run = client.actor("logiover/finn-no-scraper").call(run_input={
    "category": "car/used",
    "searchQuery": "BMW",
    "maxResults": 500,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(items)
print(df[["model", "year", "mileage", "price", "fuelType", "dealer"]].head(20))
```

## Recruitment intelligence — jobs by company

```python
from collections import Counter

run = client.actor("logiover/finn-no-scraper").call(run_input={
    "category": "job/fulltime",
    "searchQuery": "developer",
    "maxResults": 500,
})

companies = Counter(
    j.get("company")
    for j in client.dataset(run["defaultDatasetId"]).iterate_items()
    if j.get("company")
)
for company, n in companies.most_common(15):
    print(f"{n:>3}  {company}")
```

## Export to Excel

```python
with open("finn-listings.xlsx", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="xlsx"))
```

Docs: [apify-client Python](https://docs.apify.com/api/client/python/)

More: [README](../README.md) · [CLI](./cli.md) · [API / cURL](./api-curl.md) · [JavaScript](./javascript.md)
