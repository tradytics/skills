# Stocks

Live FMV [stock quotes](https://tradytics.com/learn/stock-market-data-api), split-adjusted OHLCV bars and full-market snapshots (Pro and Enterprise, powered by Massive), plus technicals, FINRA short interest, short volume and corporate actions.

## Quotes

`GET /stocks/quotes` (scope `market`, cursor-paged)

Live Fair Market Value [quotes](https://tradytics.com/learn/stock-market-data-api) for up to 100 tickers, or the full US market ranked by dollar volume (Pro and Enterprise, powered by Massive). Includes premarket, regular, after-hours and overnight prices; stock bid/ask quotes are not included.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Comma-separated tickers, up to 100. Omit for the full market ranked by dollar volume. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol, name` | string | Ticker and short name. |
| `date` | string | The session the price, change and volume are from: today, or the last one the symbol traded in. |
| `price` | number | Latest Fair Market Value (FMV) price, including premarket, regular, after-hours and overnight sessions. |
| `price_at` | string | UTC timestamp of the price observation. Null when only the prior close is available. |
| `session` | string | Trading phase of the price: `overnight`, `premarket`, `regular`, `after_hours` or `closed`. |
| `regular_close` | number | Regular-session close for the quote date when available. |
| `stale` | boolean | True when no fresh trade or FMV update has arrived for the active session. |
| `volume_source` | string | `consolidated`, `minute_bars` or `daily`. Null for an index. |
| `change, change_pct` | number | Change from the previous close, in dollars and percent. |
| `previous_close` | number | The previous session's close. |
| `open` | number | Session opening price when available. |
| `volume` | integer | Shares traded that session; null for an index. |
| `dollar_volume_usd` | integer | Dollars traded that session; null for an index. |
| `gap_pct` | number | The open against the previous close (before the open, the premarket move); null before the first trade. |
| `relative_volume` | number | Session volume relative to prior average volume; null when unavailable. |

## Bars

`GET /stocks/bars` (scope `market`, cursor-paged)

Split-adjusted [OHLCV bars](https://tradytics.com/learn/stock-market-data-api) with VWAP, oldest first, across US stocks, ETFs, ADRs and headline indices (Pro and Enterprise, powered by Massive). Supports `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d` and `1w`.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Ticker symbol, e.g. `AAPL`. Required. |
| `timeframe` | query | string | `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d` or `1w`. Default `1d`. |
| `from` | query | string | Start of the range, `YYYY-MM-DD` or an RFC 3339 time. Weekly bars start Monday. |
| `to` | query | string | End of the range, `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `limit` | query | integer | Rows per page, up to 5000. Default `500`. |
| `cursor` | query | string | `next_cursor` from the previous page: the bars before it. |

| Field | Type | Description |
| --- | --- | --- |
| `time` | string | Bar start, UTC. Intraday bars align to New York time; daily and weekly bars carry the session date at 00:00 UTC. |
| `open, high, low, close` | number | OHLC prices. |
| `volume` | integer | Shares traded; null for an index. |
| `vwap` | number | Volume-weighted average price of the bar; null for an index. |

## Market snapshot

`GET /stocks/snapshot` (scope `market`, cursor-paged)

Full-market US stock [snapshot](https://tradytics.com/learn/stock-market-data-api) ranked by move, volume, dollar volume, relative volume or market cap (Pro and Enterprise, powered by Massive).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `sort` | query | string | `change_pct`, `change`, `price`, `volume`, `dollar_volume_usd`, `relative_volume`, `market_cap_usd` or `symbol`. Default `dollar_volume_usd`. |
| `order` | query | string | `asc` or `desc`. Default `desc`. |
| `kind` | query | string | `stock`, `etf`, `adr` or `index`. |
| `sector` | query | string | One sector, e.g. `Technology` or `Financial Services`. |
| `min_market_cap_usd` | query | number | Only companies at least this large. |
| `min_dollar_volume_usd` | query | number | Only symbols trading at least this much in the session. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol, name, kind` | string | Ticker, short name, `stock`, `etf`, `adr` or `index`. |
| `sector, industry` | string | The company's sector and industry; null for funds and indices. |
| `market_cap_usd` | integer | Shares outstanding at the current price. |
| `meta.date` | string | The session the price, change and volume are from. |
| `price, change, change_pct` | number | FMV price and its change from the previous close. |
| `volume, dollar_volume_usd` | integer | Shares and dollars traded that session. |
| `relative_volume` | number | Session volume relative to prior volume. |

## Technicals

`GET /stocks/technicals` (scope `market`)

A [technical rating](https://tradytics.com/learn/stock-market-data-api) with the signals, moving averages and oscillators behind it, and monthly seasonality through the latest session.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Ticker symbol, e.g. `AAPL`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Ticker. |
| `price` | number | Latest FMV price (Pro and Enterprise, plus headline indices on all plans). |
| `rating` | number | -1 (strong sell) to 1 (strong buy). |
| `signals[]` | array | `name` and `lean` (-1, 0 or 1). |
| `moving_averages[]` | array | `name`, `days`, `average` (`simple` or `exponential`), `value`, `price_above`. |
| `oscillators[]` | array | `name` (RSI, MFI, stochastic, CCI), `value`, `overbought` and `oversold` levels. |
| `macd, macd_signal, adx, atr` | number | MACD (12, 26, 9) and its signal line, ADX, average true range in dollars. |
| `seasonality[]` | array | `month`, `up_years`, `down_years`. |

## Short interest

`GET /stocks/short-interest` (scope `market`, cursor-paged)

[Short interest](https://tradytics.com/learn/tradytics-research-pages) at every FINRA settlement date, twice a month, newest first. Data is sourced from FINRA.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Ticker symbol, e.g. `AAPL`. Required. |
| `from` | query | string | First day, `YYYY-MM-DD`. |
| `to` | query | string | Last day, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol, settlement_date` | string | Ticker and settlement date. |
| `short_interest` | integer | Shares sold short. |
| `average_daily_volume` | integer | Average daily shares traded. |
| `days_to_cover` | number | Short interest over average daily volume. |
| `previous_short_interest` | integer | Short interest at the prior FINRA settlement date. |
| `change_shares, change_pct` | number | Change in short interest versus the prior settlement date, in shares and percent. |
| `market_class` | string | FINRA market class code (e.g. `NNM`, `NYSE`, `OTC`). |
| `stock_split, revision` | boolean | Whether FINRA flagged a split adjustment or settlement revision. |

## Short volume

`GET /stocks/short-volume` (scope `market`, cursor-paged)

Daily [off-exchange short sale volume](https://tradytics.com/learn/dark-pool-volume-vs-short-volume) reported to FINRA, newest first. Data is sourced from FINRA.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Ticker symbol, e.g. `AAPL`. Required. |
| `from` | query | string | First day, `YYYY-MM-DD`. |
| `to` | query | string | Last day, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol, date` | string | Ticker and session. |
| `short_volume, short_exempt_volume` | integer | Shares sold short, and those exempt. |
| `total_volume` | integer | All shares reported. |
| `short_volume_ratio` | number | Short volume over total volume, decimal. |
| `non_exempt_volume` | integer | Non-exempt short sale shares (`short_volume - short_exempt_volume`). |
| `nyse_short_volume, nasdaq_carteret_short_volume, nasdaq_chicago_short_volume, adf_short_volume, orf_short_volume` | integer | Per-venue FINRA TRF, ADF and ORF short sale share counts. |
| `markets` | string | Comma-separated FINRA reporting facility codes present for the session. |

## Dividends and splits

`GET /stocks/corporate-actions` (scope `market`, cursor-paged)

Dividends and splits, newest first: one symbol's whole history, or the whole market's within up to 93 days (default a week back to a month ahead).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | One ticker. Omit for the whole market. |
| `type` | query | string | `dividend` or `split`. Default both. |
| `from` | query | string | First day, `YYYY-MM-DD`. |
| `to` | query | string | Last day, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id, symbol, type` | string | The action, its ticker, `dividend` or `split`. |
| `date` | string | Ex-dividend date, or the split's execution date. |
| `declaration_date, record_date, pay_date` | string | Dividends: when declared, recorded and paid. |
| `amount, currency` | mixed | Dividends: cash per share and its currency. |
| `frequency` | integer | Dividends: payments a year (0 one-off). |
| `distribution` | string | Dividends: `recurring`, `special` and the like. |
| `split_from, split_to` | number | Splits: old shares for new (1 to 4 is a 4-for-1). |
| `split_type` | string | `forward_split`, `reverse_split` or `stock_dividend`. |
| `adjustment_factor` | number | What earlier prices are multiplied by for this action. |
