# Despegar Hotel Scraper: Python & JavaScript examples

Download hotel and vacation rental prices, discounts and availability on Despegar for a destination and travel dates as JSON, CSV or Excel.

These examples use the [Despegar Hotel Scraper](https://apify.com/knagymate/despegar-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Despegar.

## What you get

- Price per night and for the whole stay, for all rooms and guests you search for
- Price before the discount and the discount in percent, when Despegar shows one
- Free cancellation and pay at property flags
- Star class, guest score and number of reviews
- Property type, address, neighborhood, coordinates and distance from downtown
- Hotels and vacation rentals in one search, or only one of them
- Prices in the currency of the country site you choose, for example USD, ARS or COP

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows.

## Who it is for

- **Hotels and revenue managers:** follow the prices of similar hotels in your area
- **Travel agencies and travel apps:** fill comparison pages and deal lists with current prices
- **Vacation rental owners:** compare your price with rentals nearby
- **Market research:** measure prices, star classes and supply in Latin American destinations

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "search": "Buenos Aires",
    "maxItems": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/despegar-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("name"), item.get("totalPrice"), item.get("priceCurrency"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  search: "Buenos Aires",
  maxItems: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/despegar-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.name, item.totalPrice, item.priceCurrency);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 properties ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 properties | $0.25 | $0.10 |
| 1,000 properties | $5.00 | $2.00 |
| 10,000 properties | $50.00 | $20.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/despegar-scraper) always shows the current ones. The examples stop at 50 properties, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Track competitor rates | 4 and 5 star hotels in Lima. No dates are set, so each scheduled run looks at a one-night stay 7 days ahead. Use `address.zone` to pick the hotels in your neighborhood. | [competitor-rates.json](examples/competitor-rates.json) | [Run it](https://apify.com/knagymate/despegar-scraper) |
| Find cheap, well-rated hotels | Lowest price first, only with a guest score of at least 8 and free cancellation, without the surrounding region. | [cheap-well-rated.json](examples/cheap-well-rated.json) | [Run it](https://apify.com/knagymate/despegar-scraper) |
| Collect hotel deals | Only offers with at least 50% off, with the price before and after the discount. | [big-discounts.json](examples/big-discounts.json) | [Run it](https://apify.com/knagymate/despegar-scraper) |
| Benchmark a vacation rental | Apartments and houses with a pool for four adults and a one-week stay. | [vacation-rentals.json](examples/vacation-rentals.json) | [Run it](https://apify.com/knagymate/despegar-scraper) |
| Price a family trip | Hotels in Cartagena for two adults and two children aged 4 and 9, up to 4,000,000 Colombian pesos for the whole stay, best rated first. | [family-stay.json](examples/family-stay.json) | [Run it](https://apify.com/knagymate/despegar-scraper) |
| Get prices in local currency | Hotels with breakfast in Mendoza on the Argentine site, with prices in pesos and texts in Spanish. | [local-currency.json](examples/local-currency.json) | [Run it](https://apify.com/knagymate/despegar-scraper) |

## FAQ

**What can I search for?** A city, neighborhood, landmark or airport, one per run. The Actor takes the first match, so add the country or city: `Lima` alone finds Lima in Ohio, `Lima, Peru` finds the capital. A neighborhood search also returns hotels in other parts of the city, so filter the results on `address.zone`. Links don't work in `search`; to find one hotel, search its city and set `propertyName`.

**What are the limits?** The Actor returns up to 100 properties by default; `maxItems` changes that. You get fewer if fewer properties match.

**Which dates are used if I leave them empty?** A one-night stay 7 days from the day of the run. Set both dates or neither.

**Do the prices include taxes?** `taxInfo` repeats the note of the country site. In these examples the US and Argentine sites say that taxes are included, and the Colombian site says that everything except VAT (IVA) is.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Despegar and with the privacy laws that apply to you.

## Related Actors by the same author

- [Despegar Reviews Scraper](https://apify.com/knagymate/despegar-reviews-scraper): full review texts from Despegar and Decolar.
- [Agoda Hotel Scraper](https://apify.com/knagymate/fast-agoda-scraper): hotel prices and availability on Agoda.
- [Hotwire Hotel Scraper](https://apify.com/knagymate/hotwire-scraper): hotel prices and Hot Rate deals.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
