---
license: cc-by-4.0
pretty_name: StatedPrice Local Service Price Index (December 2026)
language:
  - en
tags:
  - local-services
  - pricing
  - economics
  - chicago
  - dallas-fort-worth
  - home-services
  - mcp
  - benchmarks
task_categories:
  - tabular-classification
size_categories:
  - n<1K
configs:
  - config_name: default
    data_files:
      - split: train
        path: statedprice-price-index-2026-12.csv
---

# StatedPrice Local Service Price Index (December 2026)

Median, low, high and average phone-verified prices for local services in Chicago and Dallas–Fort Worth, published by [StatedPrice](https://statedprice.com). This snapshot covers **127 bookable offers from 52 shops across 8 markets**, summarized as **32 metro × service rows**. Prices were verified by phone between December 21 and December 23, 2026. Every price in the index can be booked online.

The index is aggregated. It contains no shop names, phone numbers, addresses, call records or internal notes.

## Files

| File | Description |
| --- | --- |
| `statedprice-price-index-2026-12.csv` | 32 rows, 19 columns, RFC 4180 CSV (UTF-8). Exported from https://statedprice.com/api/price-index.csv |
| `statedprice-price-index-2026-12.json` | Same 32 rows plus a `summary` block, `index_name`, `methodology_url` and `license`. Exported from https://statedprice.com/api/price-index.json |
| `zenodo-metadata.json` | Ready-to-use Zenodo deposit metadata |

The live index is always available at https://statedprice.com/price-index (CSV: https://statedprice.com/api/price-index.csv, JSON: https://statedprice.com/api/price-index.json).

## Schema

| Column | Type | Description |
| --- | --- | --- |
| `metro_slug` | string | Metro identifier used in StatedPrice URLs: `chicago-il` or `dallas-fort-worth-tx` |
| `metro_name` | string | Display name: Chicago or Dallas–Fort Worth |
| `market_slug` | string | Service category: `pest-control`, `house-cleaning`, `hvac-heating`, `pet-grooming` |
| `market_name` | string | Display name of the category |
| `service_slug` | string | Specific service, e.g. `standard-house-cleaning-3b2b` |
| `service_name` | string | Display name of the service |
| `is_come_to_you` | boolean | `true` for services performed at the customer's home (pest control, house cleaning, HVAC); `false` for shop-based dog grooming |
| `bookable_shops` | integer | Number of bookable shops with a verified price for this service |
| `bookable_offers` | integer | Number of bookable priced offers for this service |
| `min_usd` | number | Lowest phone-verified price, USD |
| `median_usd` | number | Median phone-verified price, USD |
| `max_usd` | number | Highest phone-verified price, USD |
| `avg_usd` | number | Mean phone-verified price, USD |
| `tax_included_yes_count` | integer | Offers where the shop confirmed sales tax is included in the stated price |
| `tax_added_at_checkout_count` | integer | Offers where tax was not confirmed as included, so estimated local sales tax is added as a separate line at checkout |
| `estimated_sales_tax_rate` | number | Estimated local sales tax rate used at checkout: 0.0825 (Texas), 0.1025 (Illinois) |
| `verified_from` | date | Earliest phone verification date among the offers in the row (YYYY-MM-DD) |
| `verified_through` | date | Latest phone verification date among the offers in the row (YYYY-MM-DD) |
| `comparison_url` | string | StatedPrice comparison page listing each shop's price for this service |

JSON `summary` fields: `total_bookable_shops`, `total_bookable_offers`, `live_markets`, `metros_covered`, `metro_names`, `index_rows`, `come_to_you_offers`, `come_to_you_share`, `tax_included_yes_offers`, `tax_added_at_checkout_offers`, `verified_from`, `verified_through`, `generated_at`, `date_modified`.

## Methodology

- **Phone-verified upfront prices.** Each price was confirmed directly with the business by phone and recorded as the price the business stated for that specific service. Website estimates and third-party listings are not used.
- **Bookable only.** Only offers that can be booked and paid online on StatedPrice are included. Shops that asked not to be listed, shops without a confirmed price, and "starting at" quotes are excluded.
- **Aggregation.** One row per metro and service. `min_usd`, `median_usd`, `max_usd` and `avg_usd` are computed over the bookable offers in that row.
- **Sales tax.** Prices are the phone-verified service price. Where a shop has not confirmed that tax is included (`tax_included` is not `yes`), estimated local sales tax (8.25% in Texas, 10.25% in Illinois) is added as its own line at checkout rather than folded into the listed price.
- **Freshness.** This snapshot matches the live index as of its `generated_at` value, 2026-12-23T19:48:51Z (December 23, 2026, 11:48 AM PT).

Full methodology: https://statedprice.com/price-index#methodology

## Links

- Price Index: https://statedprice.com/price-index
- For AI agents: https://statedprice.com/for-agents
- MCP server (Streamable HTTP): https://statedprice.com/mcp

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to reuse with attribution to StatedPrice and a link to https://statedprice.com/price-index.

## Citation

Cite this dataset: Zenodo DOI [10.5281/zenodo.25869282](https://doi.org/10.5281/zenodo.25869282) (December 2026 snapshot).

```bibtex
@misc{statedprice_price_index_2026_12,
  title        = {StatedPrice Local Service Price Index (December 2026)},
  author       = {Van Slooten, Nicholas},
  year         = {2026},
  publisher    = {StatedPrice},
  howpublished = {\url{https://statedprice.com/price-index}},
  note         = {Phone-verified upfront prices for local services in Chicago and Dallas--Fort Worth. Licensed under CC BY 4.0.}
}
```

Suggested attribution: "StatedPrice Local Service Price Index, https://statedprice.com/price-index, CC BY 4.0."
