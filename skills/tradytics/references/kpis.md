# KPIs

Leading company-specific operating indicators across US stocks: monthly supplier revenues, regional vehicle deliveries and registrations, product pricing, App Store rankings, demand proxies and hiring trends. Every reading includes its measurement unit, source publication, URL, primary-source flag and verbatim excerpt.

## KPIs

`GET /kpis` (scope `research`, cursor-paged)

One company's leading operating KPI readings, newest first, deduplicated by reporting period with source URLs and verbatim excerpts.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Ticker, e.g. `AAPL`. Required. |
| `kpi` | query | string | KPI ids, comma separated, e.g. `tsmc_monthly_revenue,hon_hai_monthly_revenue`. Default every KPI. |
| `kind` | query | string | `operating` (supplier revenues, deliveries, pricing, demand and hiring) or `app_rank` (App Store chart rankings). |
| `from` | query | string | Readings recorded on or after, `YYYY-MM-DD`. |
| `to` | query | string | Readings recorded on or before, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Ticker. |
| `kpi` | string | KPI id, e.g. `tsmc_monthly_revenue`. |
| `name` | string | Readable name, e.g. `TSMC monthly revenue`. |
| `period` | string | Reporting period the reading refers to, e.g. `2026-10` or `2026-12-05`. |
| `period_end` | string | Date the reading was recorded, `YYYY-MM-DD`. |
| `value` | number | Numeric reading in `unit`. |
| `unit` | string | Measurement unit, e.g. `NTD millions`, `vehicles`, `USD per chip`, `percent`, `rank`, `open roles`. |
| `kind` | string | `operating` (supplier revenues, deliveries, pricing, demand and hiring) or `app_rank` (App Store chart rankings). |
| `source` | string | Publisher or source series name. |
| `source_url` | string | The source document or page URL. |
| `primary_source` | boolean | `true` when read directly from the official primary publisher (company IR, government agency, exchange or official tracker). |
| `quote` | string | Short excerpt from the source holding the number. |

Request: `GET https://tradytics.com/api/public/v1/kpis?symbol=AAPL&kpi=tsmc_monthly_revenue&apiKey=YOUR_API_KEY`

## KPI definitions

`GET /kpis/definitions` (scope `research`, cursor-paged)

The operating KPIs covered for one company or across every covered company, with each series' latest value, reporting span and reading count.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Ticker, e.g. `AAPL`. Default every company covered. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `kpi` | string | KPI id. |
| `symbol` | string | Ticker. |
| `name` | string | Readable KPI name. |
| `unit` | string | Measurement unit, e.g. `NTD millions`, `vehicles`, `USD per chip`, `percent`, `rank`, `open roles`. |
| `kind` | string | `operating` (supplier revenues, deliveries, pricing, demand and hiring) or `app_rank` (App Store chart rankings). |
| `source` | string | Publisher or source series name. |
| `latest_value` | number | Most recent numeric reading. |
| `as_of` | string | Reporting period of the latest reading. |
| `first_period` | string | Earliest reporting period with a reading. |
| `last_period` | string | Latest reporting period with a reading. |
| `first_date` | string | Earliest reading date, `YYYY-MM-DD`. |
| `last_date` | string | Latest reading date, `YYYY-MM-DD`. |
| `readings` | integer | Distinct period readings available for this series. |

Request: `GET https://tradytics.com/api/public/v1/kpis/definitions?symbol=AAPL&apiKey=YOUR_API_KEY`
