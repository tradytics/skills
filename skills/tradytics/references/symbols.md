# Symbols

Every US stock, fund and index Tradytics tracks, and each one's profile.

## List symbols

`GET /symbols` (scope `market`, cursor-paged)

Listed US stocks, ETFs, ADRs and indices Tradytics tracks, most traded first. Search by ticker or name with `q`.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `q` | query | string | Matches the start of a ticker or any part of a name. |
| `kind` | query | string | `stock`, `etf`, `adr` or `index`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Ticker. |
| `name` | string | Short company or fund name. |
| `kind` | string | `stock`, `etf`, `adr` or `index`. |

## Symbol

`GET /symbols/{symbol}` (scope `market`)

One symbol: its name, kind, sector, industry and market cap, plus live FMV quote summary and intraday bar flag on Pro and Enterprise (and for headline indices on all plans).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | path | string | Ticker symbol, e.g. `AAPL`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Stock, ETF, ADR, or index ticker symbol. |
| `name` | string | Short company, fund, or index name. |
| `kind` | string | Security classification (`stock`, `etf`, `adr`, or `index`). |
| `sector` | string | Company sector classification. |
| `industry` | string | Company industry classification. |
| `market_cap_usd` | integer | Market capitalization in USD. |
| `intraday_bars` | boolean | Whether intraday bars are tracked for this symbol (Pro, Enterprise and headline indices). |
| `quote` | object | Live quote summary matching `/stocks/quotes` without `symbol` and `name` (Pro, Enterprise and headline indices). |
