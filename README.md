# Seller fees, EU parcel charges and travel prices (CSV)

Small tables you can open in a sheet or load in code: what a parcel from outside the EU costs to import, VAT rates in 30 European countries, eBay fees by category, the number carriers divide by to turn box size into weight, and dated prices for travel eSIMs and VPN renewals.

Each table says when its rows were read. Most rows link to the page they came from.

## What a small parcel into the EU pays (27 December 2026)

| Charge | Amount | Counted per | Since | Status |
|---|---|---|---|---|
| EU customs duty, parcels up to €150 | €3 | distinct item | 1 July 2026 | In force until 1 July 2028 |
| EU handling fee | €2 | distinct item | 1 November 2026 | In force |
| Italy, parcels up to €150 | €2 | parcel | planned for 1 January 2027 | Not charged in 2026. The draft 2027 budget would cancel it |
| France, national tax | €2 | | March 2026 | Abolished 1 July 2026 |
| Romania, logistics fee | 25 lei | parcel | 1 January 2026 | Repealed for parcels delivered from 1 November 2026 |

Import VAT comes on top. "Distinct item" means a different customs classification: two identical jumpers count once, a jumper and a backpack count twice.

The Italian and Romanian rows come from secondary sources. The other rows were read on customs or tax authority pages. The `source_type` column in [`eu-parcel-charges.csv`](data/eu-parcel-charges.csv) shows which is which.

### Example

Two jumpers at €15 each and a backpack at €10, with €5 shipping, sent to Ireland:

- customs duty: 2 × €3 = €6
- handling fee: 2 × €2 = €4
- VAT at 23% on €55 (goods, shipping, duty and fee) = €12.65
- total: **€22.65**, before any fee the carrier adds

This is [Irish Revenue's own example](https://www.revenue.ie/en/customs/individuals/union-handling-fee/how-the-fee-applies.aspx). For another country, use its rate from `europe-vat-rates.csv` or the [EU VAT calculator](https://whoawant.com/en/tools/eu-vat-ioss-calculator/).

## Files

| File | Rows | What is in it |
|---|---|---|
| [`eu-parcel-charges.csv`](data/eu-parcel-charges.csv) | 5 | EU and national charges on small parcels, with start and end dates |
| [`europe-vat-rates.csv`](data/europe-vat-rates.csv) | 30 | Standard and lower VAT rates: 27 EU countries, UK, Switzerland, Norway |
| [`ebay-final-value-fees.csv`](data/ebay-final-value-fees.csv) | 125 | eBay US and UK selling fees by category |
| [`parcel-dim-divisors.csv`](data/parcel-dim-divisors.csv) | 5 | Dimensional weight divisors for UPS, FedEx, USPS and DHL Express |
| [`esim-prices.csv`](data/esim-prices.csv) | 41 | Travel eSIM list prices, 10 GB for 30 days (Holafly: unlimited), six destinations |
| [`esim-prices-history.csv`](data/esim-prices-history.csv) | 41 | The same prices, one set of rows per reading |
| [`vpn-renewal-prices.csv`](data/vpn-renewal-prices.csv) | 7 | VPN price for the first term and after it |

Two details that are easy to get wrong:

- **eBay:** the `method` column says whether the second rate applies to the whole sale or only to the part above the limit.
- **USPS:** the divisor is 139 since 12 July 2026 (it was 166). It only applies to parcels over 1,728 cubic inches.

## Load it

```python
import csv

with open("data/europe-vat-rates.csv", encoding="utf-8") as f:
    vat = {r["country_code"]: float(r["standard_rate_pct"]) for r in csv.DictReader(f)}

goods, shipping, distinct_items = 40, 5, 2
charges = distinct_items * (3 + 2)
tax = (goods + shipping + charges) * vat["IE"] / 100
print(round(charges + tax, 2))  # 22.65
```

This covers parcels up to €150. Above that, normal customs duty replaces the €3.

## Known gaps

- National parcel charges were only checked for Italy, France and Romania. Other countries may have their own.
- The eBay table leaves out vehicles, listing fees and store prices.
- The eSIM table has one plan size and one reading so far (22 December 2026).
- Prices are list prices before tax and discount codes.
- This is data, not customs or tax advice.

## Corrections

Open an issue with the file, the row and a link to the right number.

## License and credit

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "WhoaWant" with a link to [whoawant.com/en/data](https://whoawant.com/en/data/).

Maintained by WhoaWant, a comparison site. It earns affiliate commission from some of the eSIM and VPN companies listed. The files contain no affiliate links.
