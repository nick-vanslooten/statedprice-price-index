---
license: cc-by-4.0
pretty_name: StatedPrice Local Service Price Index (January 2027)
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
size_categories:
  - n<1K
configs:
  - config_name: default
    data_files:
      - split: train
        path: home-services-prices-january-2027.csv
  - config_name: offers
    data_files:
      - split: train
        path: home-services-prices-january-2027-offers.csv
---

# StatedPrice Local Service Price Index (January 2027)

**Canonical source: [Local Home Services Price Report, January 2027: Dallas–Fort Worth and Chicago](https://statedprice.com/reports/home-services-prices-january-2027)** — https://statedprice.com/reports/home-services-prices-january-2027

This January 2027 release (version 2027-01) contains **88 phone-verified prices from 38 bookable shops** in Dallas–Fort Worth (25 shops, 54 prices) and Chicago (13 shops, 34 prices), summarized as **28 metro × service rows**. It covers pest control, house cleaning, heating tune-ups and dog grooming. Prices were verified by phone between December 21, 2026 and January 2, 2027.

The files are exact copies of the report downloads after the January 2, 2027 sales-tax correction. The December 2026 release added estimated sales tax of 10.25% in Illinois and 8.25% in Texas wherever a shop had not confirmed tax was included. Under the corrected rules used here, Illinois services and Texas residential HVAC tune-ups and maintenance carry no sales tax.

## January 2027 findings

- A standard house cleaning for a 3 bed / 2 bath home has a median of **$405 in Dallas–Fort Worth** (4 shops, range $274.96–$495.43) and **$295 in Chicago** (4 shops, range $219–$306). The Dallas–Fort Worth median is 37.3% higher.
- Pest control medians are lower in Dallas–Fort Worth than in Chicago: one-time pest control is $243.56 versus $289, and quarterly pest control is $119.97 versus $175.
- A furnace tune-up has a median of $129 in Dallas–Fort Worth and $98.50 in Chicago, with 3 shops in each metro.
- Only **3 of 38 shops** (7 of 88 prices) confirmed that sales tax is included in their stated price.
- Checkout adds no sales tax to **48 of 88 prices**: the 7 with tax included, all 34 Chicago prices, and 7 Texas heating prices. The other **40 prices** add an estimated 8.25%.
- Of 27 rows that also appear in the December 23, 2026 snapshot, 13 have the same median and 14 have a higher median. The December snapshot had 52 bookable shops and 127 prices. A January 2, 2027 audit kept only shops that can be booked with card checkout and corrected some prices, so these differences mainly reflect which shops are listed.

### Dallas–Fort Worth and Chicago side by side

| Service | DFW median (n) | Chicago median (n) | DFW vs Chicago |
| --- | --- | --- | --- |
| One-time pest control | $243.56 (11) | $289 (2) | -15.7% |
| Quarterly pest control | $119.97 (3) | $175 (3) | -31.4% |
| Rodent control | $150 (2) | $319 (1) | -53.0% |
| Deep house cleaning, 3 bed / 2 bath | $442.74 (5) | $400 (4) | +10.7% |
| Move-out house cleaning, 3 bed / 2 bath | $473.05 (5) | $440 (4) | +7.5% |
| Standard house cleaning, 2 bed / 2 bath | $235.99 (3) | $239 (5) | -1.3% |
| Standard house cleaning, 3 bed / 2 bath | $405 (4) | $295 (4) | +37.3% |
| Standard house cleaning, 4 bed / 3 bath | $683.92 (2) | $374 (5) | +82.9% |
| Furnace tune-up | $129 (3) | $98.50 (3) | +31.0% |
| Heating maintenance plan | $265 (3) | $299 (2) | -11.4% |

## Files

| File | Description |
| --- | --- |
| [home-services-prices-january-2027.csv](https://statedprice.com/reports/home-services-prices-january-2027.csv) | 28 rows, 16 columns: one row per metro and service |
| [home-services-prices-january-2027-offers.csv](https://statedprice.com/reports/home-services-prices-january-2027-offers.csv) | 88 rows, 13 columns: one row per price, with the public shop name and tax estimates |
| [home-services-prices-january-2027.json](https://statedprice.com/reports/home-services-prices-january-2027.json) | Summary, methodology, both tables, metro comparisons, same-shop cleaning comparisons by home size, sales-tax counts, and price conditions for each offer |

All data files are UTF-8. The January files name the public businesses but contain no phone numbers, street addresses, customer data, call records or internal notes.

If December 2026 files (`statedprice-price-index-2026-12.csv` and `statedprice-price-index-2026-12.json`) are present alongside this release, they are a historical copy only. They use the previous tax estimates and should not be used for current prices or taxes. The current live index is at https://statedprice.com/price-index.

## Methodology

- Prices come from phone calls in which a StatedPrice caller asked each shop for its price for a specific job, such as a standard clean for a 3 bed / 2 bath home. The price recorded is the one the shop stated on that call.
- Only bookable shops are included: shops with at least one phone-verified price that can be booked and paid by card through StatedPrice checkout. Shops that only give estimates, or that we cannot book online, are left out. This edition covers 38 shops and 88 prices.
- Prices were verified between Dec 21, 2026 and Jan 2, 2027.
- The stated price is the amount charged at checkout. Where a shop quoted a range, the top of the range is used, which is the amount authorized at checkout.
- Prices are before sales tax unless the shop confirmed tax is included. Sales tax at checkout depends on the state and the service: in Texas, house cleaning, pest control and dog grooming are taxable, so estimated local sales tax (8.25%) is added where tax is not confirmed as included, while residential HVAC tune-ups and maintenance are not taxable. Illinois does not tax these services, so checkout adds no sales tax in Chicago. The estimated_sales_tax_rate and estimated_total_with_tax_usd columns use these rules.
- The median is the middle price when prices are sorted from low to high. When a row has an even number of prices, the upper of the two middle prices is used, the same convention as the StatedPrice Price Index. With two shops, the median is the higher price.
- Samples are small. Each table shows the number of shops (n) behind every figure, and rows with fewer than 3 shops should be read as examples, not market averages.
- Changes since the December 23, 2026 Price Index snapshot compare two different sets of shops. On January 2, 2027 a bookable audit paused shops that could not be booked with card checkout and corrected some prices, including adding a 3% card fee to Green Cleaning DFW prices. A change in a median can come from shops entering or leaving the list, not from shops changing prices.

Note: one Dallas–Fort Worth quarterly pest control offer, from GoGo Gecko Pest Control, is billed monthly at $49.95 (one-year contract; first service is free, followed by 11 monthly payments of $49.95 plus tax). It is listed at that monthly amount.

## Columns

### Summary CSV

| Column | Description |
| --- | --- |
| `metro` | Metro: Chicago or Dallas–Fort Worth |
| `category` | Service category |
| `service` | Specific service |
| `bookable_shops` | Number of bookable shops with a verified price for this service |
| `bookable_offers` | Number of bookable prices |
| `low_usd` | Lowest stated price, USD |
| `median_usd` | Median stated price, USD |
| `high_usd` | Highest stated price, USD |
| `tax_included_offers` | Number of prices where the shop confirmed sales tax is included |
| `verified_from` | Earliest phone verification date, YYYY-MM-DD |
| `verified_through` | Latest phone verification date, YYYY-MM-DD |
| `dec_23_2026_median_usd` | Median in the December 23, 2026 Price Index; empty if not listed then |
| `dec_23_2026_shops` | Number of shops in the December 23, 2026 snapshot; empty if not listed then |
| `median_change_usd` | January median minus December median, USD; empty if there is no December baseline |
| `comparison_url` | StatedPrice page comparing shops for this service |
| `notes` | Notes on pricing units or conditions |

### Offers CSV

| Column | Description |
| --- | --- |
| `metro` | Metro |
| `category` | Service category |
| `service` | Specific service |
| `shop` | Public business name of the shop |
| `offer_label` | Public name of the offer |
| `stated_price_usd` | Price stated by the shop, USD |
| `price_unit` | Billing unit, such as per visit, per dog, per month, or per annual plan |
| `price_type` | fixed or range; for a range, the stated price is the top of the range |
| `tax_included` | Whether the shop said sales tax is included: yes, no, or unknown |
| `estimated_sales_tax_rate` | Estimated sales tax rate added at checkout: 0 or 0.0825 |
| `estimated_total_with_tax_usd` | Stated price plus estimated sales tax, USD |
| `verified_date` | Phone verification date, YYYY-MM-DD |
| `shop_url` | StatedPrice page for the shop |

## Quick start

```python
import pandas as pd

summary = pd.read_csv("https://statedprice.com/reports/home-services-prices-january-2027.csv")
offers = pd.read_csv("https://statedprice.com/reports/home-services-prices-january-2027-offers.csv")
print(summary[["metro", "service", "bookable_shops", "low_usd", "median_usd", "high_usd"]])
```

## Links

- Canonical report: https://statedprice.com/reports/home-services-prices-january-2027
- For AI agents: https://statedprice.com/for-agents
- MCP server (Streamable HTTP): https://statedprice.com/mcp
- Previous dataset version (December 2026): https://doi.org/10.5281/zenodo.25869282

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to reuse with attribution to StatedPrice and a link to https://statedprice.com/reports/home-services-prices-january-2027.

## Citation

StatedPrice. (2027). Local Home Services Price Report, January 2027: Dallas–Fort Worth and Chicago. Retrieved from https://statedprice.com/reports/home-services-prices-january-2027

Suggested attribution: "StatedPrice, Local Home Services Price Report, January 2027, https://statedprice.com/reports/home-services-prices-january-2027, CC BY 4.0."
