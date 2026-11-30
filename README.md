# Australia Working Tariff - 5,735 codes with duty rates

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/au-working-tariff) ![Licence](https://img.shields.io/badge/licence-CC_BY_3.0_Australia-blue) ![Records](https://img.shields.io/badge/records-5%2C735-green)

Search 5,735 Australian Customs Tariff (Schedule 3, ABF Working Tariff) codes with rates and units by code or description. Embedded CC BY data, pay per record.

## What you get
- **5,735 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [Australia Working Tariff - 5,735 codes with duty rates on Apify](https://apify.com/phonic_lily/au-working-tariff).

## One record
```json
{
  "tariff_code": "0101.21.00",
  "hs4": "0101",
  "statistical_code": "21",
  "chapter": "01",
  "description": "-- Pure-bred breeding animals",
  "unit": "No",
  "rate": "Free"
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/au-working-tariff').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~au-working-tariff/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `tariff_code` | Tariff code. |
| `hs4` | HS heading, derived. |
| `statistical_code` | Statistical code. |
| `chapter` | Chapter. |
| `description` | Description. |
| `unit` | Unit. |
| `rate` | Rate. |

## Data, licence and attribution
Australian Border Force Working Tariff (Schedule 3), published on abf.gov.au where 'All material presented on this website is provided under a Creative Commons Attribution 3.0 Australia licence' (checked 2026-07-23). Header rows without a rate are omitted. Informational only; the Customs Tariff Act prevails. Null means the source gives no value; it is never 0.

**Licence:** CC BY 3.0 Australia

**Attribution:** Source: Australian Border Force / Department of Home Affairs, Working Tariff Schedule 3 (CC BY 3.0 Australia).

Snapshot date: 2026-07. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/au-working-tariff.html](https://adminglobalcostdata.github.io/datasets/au-working-tariff.html).

Same theme:
- [EU TARIC Tariff Measures - 162k duties by HS code](https://github.com/adminglobalcostdata/eu-taric-tariff-measures)
- [UK Tariff Quotas 2026 - 779 quotas with volumes](https://github.com/adminglobalcostdata/uk-trade-tariff-quotas)
- [US HTS Tariff - 14,300 codes with duty rates](https://github.com/adminglobalcostdata/us-hts-tariff)
- [Canada Customs Tariff: 12,463 Items & Rates](https://github.com/adminglobalcostdata/ca-customs-tariff)
- [HS Code Concordance - US, EU, Canada, Australia](https://github.com/adminglobalcostdata/customs-hs-code-concordance)
- [HS Code Duties and Trade Flows: US EU CA AU](https://github.com/adminglobalcostdata/hs-code-duties-and-trade-flows)
