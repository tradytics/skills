# Takes

Virtual thematic Long and Short ETFs built from SEC filing signals and marked live against SPY, with constituent legs and verbatim MD&A source quotes.

## List takes

`GET /takes` (scope `research`, cursor-paged)

Active or closed thematic Long/Short baskets ranked by alpha vs SPY.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `status` | query | string | `active`, `closed` or `all`. Default `active`. |
| `direction` | query | string | `long` or `short`. Default both. |
| `symbol` | query | string | Only takes holding this ticker. |
| `limit` | query | integer | Rows per page, up to 200. Default `50`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id, status, direction, name` | string | Take id, `active` or `closed`, `long` or `short`, and theme name. |
| `take, bullets[]` | mixed | One-line thesis and supporting thesis bullets. |
| `horizon_label, horizon_days, entry_date, close_date, close_reason, days_held` | mixed | Holding window, entry/close dates and days held. |
| `return_pct, spy_return_pct, alpha_pct, max_gain_pct, max_drawdown_pct` | number | Return, SPY return, alpha vs SPY, peak gain and max drawdown, percent. |
| `ticker_count, tickers[]` | mixed | Number of constituent legs and summary rows (`symbol`, `company`, `entry_price`, `mark_price`, `raw_return_pct`, `return_pct`). |

Request: `GET https://tradytics.com/api/public/v1/takes?limit=10&apiKey=YOUR_API_KEY`

## One take

`GET /takes/{id}` (scope `research`)

One virtual thematic ETF with every constituent leg, filing metrics, verbatim MD&A quote and daily return curve vs SPY.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `id` | path | string | A take's `id`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `id, status, direction, name` | string | Take id, `active` or `closed`, `long` or `short`, and theme name. |
| `take, bullets[]` | mixed | One-line thesis and supporting thesis bullets. |
| `horizon_label, horizon_days, entry_date, close_date, close_reason, days_held` | mixed | Holding window, entry/close dates and days held. |
| `return_pct, spy_return_pct, alpha_pct, max_gain_pct, max_drawdown_pct` | number | Return, SPY return, alpha vs SPY, peak gain and max drawdown, percent. |
| `ticker_count, tickers[]` | mixed | Number of constituent legs and summary rows (`symbol`, `company`, `entry_price`, `mark_price`, `raw_return_pct`, `return_pct`). |
| `legs[]` | array | `symbol`, `company`, `weight`, `entry_price`, `mark_price`, `raw_return_pct`, `return_pct`, `filing_date`, `metrics`, `mda_quote`. |
| `curve[]` | array | Daily return series: `date`, `return_pct`, `spy_return_pct`. |

Request: `GET https://tradytics.com/api/public/v1/takes/{id}?apiKey=YOUR_API_KEY`
