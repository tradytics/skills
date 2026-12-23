# Market

The [US stock market](https://tradytics.com/learn/stock-market-data-api) at a glance: whether it's open, the headline indices, breadth, and every sector and theme.

## Market status

`GET /market/status` (scope `market`)

Whether the market is open now, the next open and close, and the holidays and early closes ahead.

| Field | Type | Description |
| --- | --- | --- |
| `open` | boolean | Whether the regular session is open. |
| `session` | string | `pre_market`, `regular`, `after_hours` or `closed`. |
| `time` | string | Current server timestamp, ISO 8601 UTC. |
| `next_open_at` | string | Next regular market open timestamp, ISO 8601 UTC. |
| `next_close_at` | string | Next regular market close timestamp, ISO 8601 UTC. |
| `holidays[]` | array | `date`, `name`, `status` (`closed` or `early_close`), and an early close's `open_at` and `close_at`, UTC. |

## Indices

`GET /market/indices` (scope `market`)

[Live index quotes](https://tradytics.com/learn/stock-market-data-api) for the S&P 500, Nasdaq 100, Russell 2000, Dow Jones Industrial Average and VIX.

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Index symbol (`SPX`, `NDX`, `RUT`, `DJI`, or `VIX`). |
| `name` | string | Index display name. |
| `price` | number | Latest index level. |
| `change` | number | Point change from the previous close. |
| `change_pct` | number | Percentage change from the previous close. |
| `previous_close` | number | Previous session closing level. |
| `time` | string | Timestamp of the quote, ISO 8601 UTC. |

## Breadth

`GET /market/breadth` (scope `market`)

[Market breadth](https://tradytics.com/learn/stock-market-data-api) across liquid US stocks and ADRs ($20M+ daily dollar volume): advancers vs decliners, return distribution buckets, and equal-weight vs cap-weighted S&P 500 performance.

| Field | Type | Description |
| --- | --- | --- |
| `up` | integer | Advancing stocks count. |
| `down` | integer | Declining stocks count. |
| `total` | integer | Total liquid stocks counted. |
| `strong_up` | integer | Stocks up 4% or more. |
| `strong_down` | integer | Stocks down 4% or more. |
| `buckets[]` | array | `min_change_pct`, `max_change_pct` (null at the open ends) and `count`, from below -4% to above 4%. |
| `equal_weight_change_pct` | number | The equal-weight S&P 500 (RSP) today. |
| `cap_weight_change_pct` | number | The S&P 500 (SPY) today. |

## Sectors and themes

`GET /market/sectors` (scope `market`)

The 11 [sectors](https://tradytics.com/learn/stock-market-data-api) through their SPDR ETFs, or investing themes as equal-weight baskets. Daily moves, member counts and rankings reflect the session in `meta.date`.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `type` | query | string | `sector` or `theme`. Default `sector`. |

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Sector name (e.g. `Healthcare`) or investing theme name. |
| `type` | string | `sector` or `theme`. |
| `etf` | string | Sectors: the SPDR ETF. Null for themes. |
| `basket` | array | Themes: the member tickers. Null for sectors. |
| `description` | string | Themes: what it holds. |
| `meta.date` | string | The session used for daily returns and rankings. |
| `date` | string | Session of the sector or theme return. |
| `stale` | boolean | Indicates whether a sector return reflects the prior completed session. |
| `price` | number | Sector SPDR ETF price (Pro and Enterprise; sectors only). |
| `change_pct` | number | Daily return percentage. |
| `return_1w_pct` | number | Trailing 1-week return percentage (sectors). |
| `return_1m_pct` | number | Trailing 1-month return percentage (sectors). |
| `return_3m_pct` | number | Trailing 3-month return percentage (sectors). |
| `return_ytd_pct` | number | Year-to-date return percentage (sectors). |
| `return_1y_pct` | number | Trailing 1-year return percentage (sectors). |
| `members` | integer | Total constituent members ($10B+ companies for sectors). |
| `members_quoted` | integer | Members actively quoted in the session. |
| `members_up` | integer | Members with positive session returns. |
| `members_down` | integer | Members with negative session returns. |
| `members_flat` | integer | Members with unchanged session returns. |
| `best[]` | array | Top three performing members today: `symbol`, `name`, `change_pct`. |
| `worst[]` | array | Bottom three performing members today: `symbol`, `name`, `change_pct`. |
