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
| `slug` | string | URL-safe fund slug, e.g. `berkshire-hathaway`. |
| `name` | string | Fund display name. |
| `manager` | string | Fund manager or firm name. |
| `quarter` | string | Latest reported 13F quarter end (`YYYY-MM-DD`). |
| `start_date` | string | Tracking inception date (`YYYY-MM-DD`). |
| `as_of` | string | Latest valuation date (`YYYY-MM-DD`). |
| `value_usd` | integer | Latest reported 13F equity value in USD. |
| `positions` | integer | Number of reported 13F positions. |
| `top20_weight` | number | Combined weight of the top 20 holdings, decimal. |
| `cagr` | number | Compound annual growth rate of the copy portfolio, decimal. |
| `cagr_spy` | number | SPY compound annual growth rate over the same window, decimal. |
| `return_1y` | number | Trailing 1-year return, decimal. |
| `return_3y` | number | Trailing 3-year cumulative return, decimal. |
| `return_5y` | number | Trailing 5-year cumulative return, decimal. |
| `return_since` | number | Cumulative return since `start_date`, decimal. |
| `max_drawdown` | number | Maximum peak-to-trough drawdown, decimal. |
| `years` | number | Length of the tracked performance history in years. |
| `top_holdings[]` | array | Top 5 positions: `symbol` and `weight` (decimal). |
| `top_buys[]` | array | Largest quarter-over-quarter buys and new stakes (`symbol`, `weight`, `change`, `shares_change`). |
| `top_sells[]` | array | Largest quarter-over-quarter trims and exits (`symbol`, `weight`, `change`, `shares_change`). |

## Tracked hedge fund book

`GET /disclosures/funds/{slug}` (scope `research`)

One tracked hedge fund's performance stats, full latest 13F holdings with weights and quarter-over-quarter changes, top buys/sells and fully sold positions.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `slug` | path | string | Fund slug, e.g. `berkshire-hathaway`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `slug` | string | URL-safe fund slug, e.g. `berkshire-hathaway`. |
| `name` | string | Fund display name. |
| `manager` | string | Fund manager or firm name. |
| `quarter` | string | Latest reported 13F quarter end (`YYYY-MM-DD`). |
| `filed_date` | string | SEC filing date of the latest 13F (`YYYY-MM-DD`). |
| `start_date` | string | Tracking inception date (`YYYY-MM-DD`). |
| `as_of` | string | Latest valuation date (`YYYY-MM-DD`). |
| `value_usd` | integer | Latest reported 13F equity value in USD. |
| `positions` | integer | Number of reported 13F positions. |
| `top20_weight` | number | Combined weight of the top 20 holdings, decimal. |
| `cagr` | number | Compound annual growth rate of the copy portfolio, decimal. |
| `cagr_spy` | number | SPY compound annual growth rate over the same window, decimal. |
| `return_1y` | number | Trailing 1-year return, decimal. |
| `return_3y` | number | Trailing 3-year cumulative return, decimal. |
| `return_5y` | number | Trailing 5-year cumulative return, decimal. |
| `return_since` | number | Cumulative return since `start_date`, decimal. |
| `max_drawdown` | number | Maximum peak-to-trough drawdown, decimal. |
| `years` | number | Length of the tracked performance history in years. |
| `top_holdings[]` | array | Top 5 positions: `symbol` and `weight` (decimal). |
| `top_buys[]` | array | Largest quarter-over-quarter buys and new stakes (`symbol`, `weight`, `change`, `shares_change`). |
| `top_sells[]` | array | Largest quarter-over-quarter trims and exits (`symbol`, `weight`, `change`, `shares_change`). |
| `holdings[]` | array | Full latest 13F book: `symbol`, `name`, `weight`, `shares`, `estimated_value_usd`, `change` (`new`, `added`, `trimmed`, `held`), `shares_change`. |
| `sold[]` | array | Positions completely exited since the prior quarter: `symbol`, `name`. |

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
| `issuer` | string | Security issuer name as filed on Form 13F. |
| `cusip` | string | Security CUSIP identifier. |
| `put_call` | string | `call` or `put` for option positions. |
| `shares` | number | Shares (or principal) held at quarter end. |
| `prior_shares` | number | Shares held in the prior quarter. |
| `shares_change` | number | Shares bought (sold if negative) over the quarter. |
| `change_pct` | number | Change in shares, percent. |
| `value_usd` | number | Market value at quarter end in dollars; a 13F filed in thousands is multiplied by 1,000. |
| `weight` | number | Share of the manager's reported book, decimal. |
| `new` | boolean | Whether the position was newly opened this quarter. |
| `closed` | boolean | Whether the position was completely exited this quarter (`shares` 0). |
| `filed_at` | string | When the 13F was accepted, UTC. |
| `accession` | string | The 13F filing. |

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
| `issuer` | string | Security issuer name as filed on Form 13F. |
| `cusip` | string | Security CUSIP identifier. |
| `put_call` | string | `call` or `put` for option positions. |
| `shares` | number | Shares (or principal) held at quarter end. |
| `prior_shares` | number | Shares held in the prior quarter. |
| `shares_change` | number | Shares bought (sold if negative) over the quarter. |
| `change_pct` | number | Change in shares, percent. |
| `value_usd` | number | Market value at quarter end in dollars; a 13F filed in thousands is multiplied by 1,000. |
| `weight` | number | Share of the manager's reported book, decimal. |
| `new` | boolean | Whether the position was newly opened this quarter. |
| `closed` | boolean | Whether the position was completely exited this quarter (`shares` 0). |
| `filed_at` | string | When the 13F was accepted, UTC. |
| `accession` | string | The 13F filing. |
