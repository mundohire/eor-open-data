# MundoHire open data: statutory employer costs and published EOR fees

Open data from [MundoHire](https://mundohire.com), an independent comparison and research site for global hiring. Published by the MundoHire Research Team.

Every row has a source URL and the date the source was opened. Figures are copied from government pages (statutory data) or from each provider's own public pricing page (fees). Gaps are stated in the `notes` column rather than filled in.

## Files

| File | Rows | What it holds |
|---|---|---|
| `data/statutory-costs.csv` / `.json` | 105 | Minimum wages (31), employer-cost items (67) and thresholds (7) for 33 countries. Amounts are in each country's own currency and legal period. No exchange rate is applied. |
| `data/eor-fees.csv` / `.json` | 11 | Starting EOR fee each provider lists on its own pricing page. Providers with no published fee are marked "Quote only" and have no numeric value. |
| `data/eor-data-accuracy-tracker.csv` / `.json` | 34 | Provider country-page figures that differed from the government source on the check date (edition 1, 27 November 2026), with status. Counts only, not a ranking. |

Row counts are as of 2 December 2026. The live versions and their notes are on the site:

- https://mundohire.com/eor-employer-cost-dataset
- https://mundohire.com/minimum-wage-and-employer-cost-by-country
- https://mundohire.com/eor-data-accuracy-tracker

## Columns

**statutory-costs:** `id, country, country_id, kind, label, value, unit, currency, applies_from, source_name, source_url, checked, notes`

**eor-fees:** `id, provider, provider_slug, published_fee, fee_usd_starting, note, stated_coverage, source_name, source_url, checked`

**eor-data-accuracy-tracker:** `edition, provider, country, provider_page_url, page_shows, government_shows, government_source, government_url, status, checked`

## Read this before you use it

- This is not a full cost of employment, not a quote, and not legal, tax or employment advice.
- Employer-cost rows are single statutory items. Not every item is listed for every worker type.
- Six countries have no single national minimum wage (Austria, Indonesia, Italy, Philippines, Sweden, Switzerland). The row says what applies instead.
- Published fees exclude salary, statutory costs, benefits, deposits and currency conversion.
- Government pages and provider pages change. Confirm each figure at its `source_url` before you rely on it.

## License

Data: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may copy, share and adapt it, including commercially, if you give credit.

Attribution example:

> MundoHire Research Team, "[row label]", MundoHire EOR Fee and Employer Cost Dataset, [source_url], checked [checked date]. https://mundohire.com/eor-employer-cost-dataset

## Disclosure

MundoHire is operated by Golden Ledger Holdings LLC, a Wyoming limited liability company. Some provider links on the MundoHire site are affiliate links and are labeled as such. Providers cannot pay to be listed or to change their position, and nothing in this repository is an endorsement of any provider.

## Corrections

Email hello@mundohire.com or open an issue with the row `id` and the source that shows the correct figure.
