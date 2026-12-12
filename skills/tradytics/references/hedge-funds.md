# Hedge funds

Tracked 13F hedge fund copy portfolios, full quarterly institutional holdings and quarter-over-quarter position changes.

## Tracked hedge funds

`GET /disclosures/funds` (scope `research`, cursor-paged)

Tracked 13F hedge fund copy portfolios with CAGR vs SPY, multi-year returns, max drawdown, AUM, top holdings and latest quarter top buys and sells.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `sort` | query | string | `cagr`, `return_1y`, `return_3y`, `return_5y`, `return_since` or `value_usd`. Default `cagr`. |
| `limit` | query | integer | Rows per page, up to 100. Default `50`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `slug, name, manager, quarter, start_date, as_of` | string | Fund slug, name, manager, latest 13F quarter end, inception date and as-of date. |
| `value_usd, positions, top20_weight` | number | Latest reported 13F equity value in USD, position count and weight in top 20 holdings (decimal). |
| `cagr, cagr_spy, return_1y, return_3y, return_5y, return_since, max_drawdown, years` | number | Copy-portfolio returns, SPY CAGR benchmark and max drawdown (decimals), plus tracked years. |
| `top_holdings[]` | array | Top 5 positions: `symbol` and `weight` (decimal). |
| `top_buys[], top_sells[]` | array | Largest quarter-over-quarter buys/new stakes and trims/exits: `symbol`, `weight`, `change`, `shares_change`. |

Request: `GET https://tradytics.com/api/public/v1/disclosures/funds?limit=10&apiKey=YOUR_API_KEY`

## Tracked hedge fund book

`GET /disclosures/funds/{slug}` (scope `research`)

One tracked hedge fund's performance stats, full latest 13F holdings with weights and quarter-over-quarter changes, top buys/sells and fully sold positions.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `slug` | path | string | Fund slug, e.g. `berkshire-hathaway`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `slug, name, manager, quarter, filed_date, start_date, as_of` | string | Fund identity, latest 13F quarter, filing date and track dates. |
| `value_usd, positions, top20_weight` | number | Reported 13F equity value in USD, position count and top 20 concentration. |
| `cagr, cagr_spy, return_1y, return_3y, return_5y, return_since, max_drawdown, years` | number | Copy-portfolio performance vs SPY (decimals). |
| `top_holdings[], top_buys[], top_sells[]` | array | Top 5 positions and biggest QoQ buys and sells. |
| `holdings[]` | array | Full latest 13F book: `symbol`, `name`, `weight`, `shares`, `estimated_value_usd`, `change` (`new`, `added`, `trimmed`, `held`), `shares_change`. |
| `sold[]` | array | Positions completely exited since the prior quarter: `symbol`, `name`. |

Request: `GET https://tradytics.com/api/public/v1/disclosures/funds/berkshire-hathaway?apiKey=YOUR_API_KEY`

## Institutional holders

`GET /disclosures/institutions` (scope `research`, cursor-paged)

Every institution that reported a stock on its 13F for a quarter, biggest position first, with what it bought or sold since the quarter before.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Ticker symbol, e.g. `AAPL`. Required. |
| `quarter` | query | string | Quarter end, `YYYY-MM-DD` or `2026Q2`. Default the latest quarter past its 45-day filing deadline. |
| `put_call` | query | string | `call` or `put`. Returns option positions instead of shares. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `quarter` | string | Quarter end, `YYYY-MM-DD`. |
| `manager` | string | The institution. |
| `cik` | integer | Its SEC CIK. |
| `symbol` | string | Ticker of the security. |
| `issuer, cusip` | string | Security as filed and its CUSIP. |
| `put_call` | string | `call` or `put` for option positions. |
| `shares` | number | Shares (or principal) held at quarter end. |
| `prior_shares` | number | Shares held in the prior quarter. |
| `shares_change` | number | Shares bought (sold if negative) over the quarter. |
| `change_pct` | number | Change in shares, percent. |
| `value_usd` | number | Market value at quarter end in dollars; a 13F filed in thousands is multiplied by 1,000. |
| `weight` | number | Share of the manager's reported book, decimal. |
| `new, closed` | boolean | Opened this quarter; exited this quarter (`shares` 0). |
| `filed_at` | string | When the 13F was accepted, UTC. |
| `accession` | string | The 13F filing. |

Request: `GET https://tradytics.com/api/public/v1/disclosures/institutions?symbol=AAPL&apiKey=YOUR_API_KEY`

## Institution holdings

`GET /disclosures/institutions/{cik}` (scope `research`, cursor-paged)

One institution's whole 13F book for a quarter, biggest position first, with the changes from the quarter before.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `cik` | path | integer | The manager's SEC CIK, e.g. `1067983` (Berkshire Hathaway). Required. |
| `quarter` | query | string | Quarter end, `YYYY-MM-DD` or `2026Q2`. Default its latest. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `quarter` | string | Quarter end, `YYYY-MM-DD`. |
| `manager` | string | The institution. |
| `cik` | integer | Its SEC CIK. |
| `symbol` | string | Ticker of the security. |
| `issuer, cusip` | string | Security as filed and its CUSIP. |
| `put_call` | string | `call` or `put` for option positions. |
| `shares` | number | Shares (or principal) held at quarter end. |
| `prior_shares` | number | Shares held in the prior quarter. |
| `shares_change` | number | Shares bought (sold if negative) over the quarter. |
| `change_pct` | number | Change in shares, percent. |
| `value_usd` | number | Market value at quarter end in dollars; a 13F filed in thousands is multiplied by 1,000. |
| `weight` | number | Share of the manager's reported book, decimal. |
| `new, closed` | boolean | Opened this quarter; exited this quarter (`shares` 0). |
| `filed_at` | string | When the 13F was accepted, UTC. |
| `accession` | string | The 13F filing. |

Request: `GET https://tradytics.com/api/public/v1/disclosures/institutions/1067983?apiKey=YOUR_API_KEY`
