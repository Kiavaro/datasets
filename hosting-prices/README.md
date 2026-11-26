# Web hosting intro vs renewal prices

Intro and renewal prices for shared web hosting plans, read on each host's own pricing page, logged out, in US dollars, before tax. No coupon code applied.

- **Page with method and FAQ:** https://kiavaro.com/data/hosting-renewal-prices/
- **Always-current CSV:** https://kiavaro.com/data/hosting-renewal-prices.csv
- **This folder:** dated snapshots, so changes over time stay visible.

## Columns (`hosting-renewal-prices-YYYY-MM-DD.csv`)
| Column | Meaning |
|---|---|
| host, plan | Host and plan name as the host shows it |
| intro_monthly_usd | Advertised monthly price for the term below |
| intro_term_months | Term the intro price requires, paid upfront |
| renewal_monthly_usd | Monthly price the host states the same term renews at |
| renewal_multiple | renewal_monthly_usd / intro_monthly_usd, one decimal |
| first_term_total_usd | intro_monthly_usd x intro_term_months |
| four_year_cost_usd | Intro months (up to 48), then renewal months to 48. Plan only: no domain, email, tax or add-ons |
| sale | Time-limited promotion behind the intro price, with its end date when stated |
| checked_at | Date the prices were read |
| source, renewal_source | The host's page showing the price (and the renewal, if different) |

## Licence and citation
CC BY 4.0. Cite as: Kiavaro, "Web hosting renewal prices vs intro prices", https://kiavaro.com/data/hosting-renewal-prices/
