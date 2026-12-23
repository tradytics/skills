# Stocks

Live FMV [stock quotes](https://tradytics.com/learn/stock-market-data-api), split-adjusted OHLCV bars and full-market snapshots (Pro and Enterprise), plus technicals, FINRA short interest, short volume and corporate actions.

## Quotes

`GET /stocks/quotes` (scope `market`, cursor-paged)

Live Fair Market Value [quotes](https://tradytics.com/learn/stock-market-data-api) for up to 100 tickers, or the full US market ranked by dollar volume (Pro and Enterprise). Includes premarket, regular, after-hours and overnight prices; stock bid/ask quotes are not included.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Comma-separated tickers, up to 100. Omit for the full market ranked by dollar volume. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Stock, ETF, or index ticker symbol. |
| `name` | string | Company, fund, or index short name. |
| `date` | string | The session the price, change and volume are from: today, or the last one the symbol traded in. |
| `price` | number | Latest Fair Market Value (FMV) price, including premarket, regular, after-hours and overnight sessions. |
| `price_at` | string | UTC timestamp of the price observation. Null when only the prior close is available. |
| `session` | string | Trading phase of the price: `overnight`, `premarket`, `regular`, `after_hours` or `closed`. |
| `regular_close` | number | Regular-session close for the quote date when available. |
| `stale` | boolean | True when no fresh trade or FMV update has arrived for the active session. |
| `volume_source` | string | `consolidated`, `minute_bars` or `daily`. Null for an index. |
| `change` | number | Dollar change from the previous close. |
| `change_pct` | number | Percentage change from the previous close. |
| `previous_close` | number | The previous session's close. |
| `open` | number | Session opening price when available. |
| `volume` | integer | Shares traded that session; null for an index. |
| `dollar_volume_usd` | integer | Dollars traded that session; null for an index. |
| `gap_pct` | number | The open against the previous close (before the open, the premarket move); null before the first trade. |
| `relative_volume` | number | Session volume relative to prior average volume; null when unavailable. |

## Bars

`GET /stocks/bars` (scope `market`, cursor-paged)

Split-adjusted [OHLCV bars](https://tradytics.com/learn/stock-market-data-api) with VWAP, oldest first, across US stocks, ETFs, ADRs and headline indices (Pro and Enterprise). Supports `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d` and `1w`.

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
| `open` | number | Opening price of the bar in USD. |
| `high` | number | Highest price of the bar in USD. |
| `low` | number | Lowest price of the bar in USD. |
| `close` | number | Closing price of the bar in USD. |
| `volume` | integer | Shares traded; null for an index. |
| `vwap` | number | Volume-weighted average price of the bar; null for an index. |

## Market snapshot

`GET /stocks/snapshot` (scope `market`, cursor-paged)

Full-market US stock [snapshot](https://tradytics.com/learn/stock-market-data-api) ranked by move, volume, dollar volume, relative volume or market cap (Pro and Enterprise).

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
| `symbol` | string | Stock, ETF, ADR, or index ticker symbol. |
| `name` | string | Short company, fund, or index name. |
| `kind` | string | Security classification (`stock`, `etf`, `adr`, or `index`). |
| `sector` | string | Company sector classification; null for funds and indices. |
| `industry` | string | Company industry classification; null for funds and indices. |
| `market_cap_usd` | integer | Shares outstanding at the current price. |
| `meta.date` | string | The session the price, change and volume are from. |
| `price` | number | Latest Fair Market Value (FMV) price in USD. |
| `change` | number | Dollar change from the previous close. |
| `change_pct` | number | Percentage change from the previous close. |
| `volume` | integer | Shares traded in the session. |
| `dollar_volume_usd` | integer | Dollar volume traded in the session, USD. |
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
| `macd` | number | MACD (12, 26, 9) line reading. |
| `macd_signal` | number | MACD 9-period signal line reading. |
| `adx` | number | Average Directional Index (ADX) trend strength. |
| `atr` | number | Average True Range (ATR) in USD. |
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
| `symbol` | string | Stock ticker symbol. |
| `settlement_date` | string | FINRA short-interest settlement date (`YYYY-MM-DD`). |
| `short_interest` | integer | Shares sold short. |
| `average_daily_volume` | integer | Average daily shares traded. |
| `days_to_cover` | number | Short interest over average daily volume. |
| `previous_short_interest` | integer | Short interest at the prior FINRA settlement date. |
| `change_shares` | integer | Change in shares sold short versus the prior settlement date. |
| `change_pct` | number | Percentage change in short interest versus the prior settlement date. |
| `market_class` | string | FINRA market class code (e.g. `NNM`, `NYSE`, `OTC`). |
| `stock_split` | boolean | Whether FINRA flagged a stock split adjustment on this settlement date. |
| `revision` | boolean | Whether FINRA flagged a settlement revision on this row. |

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
| `symbol` | string | Stock ticker symbol. |
| `date` | string | Trading session date (`YYYY-MM-DD`). |
| `short_volume` | integer | Total off-exchange shares sold short. |
| `short_exempt_volume` | integer | Off-exchange short-exempt shares sold short. |
| `total_volume` | integer | All shares reported. |
| `short_volume_ratio` | number | Short volume over total volume, decimal. |
| `non_exempt_volume` | integer | Non-exempt short sale shares (`short_volume - short_exempt_volume`). |
| `nyse_short_volume` | integer | FINRA/NYSE TRF short sale share count. |
| `nasdaq_carteret_short_volume` | integer | FINRA/Nasdaq TRF Carteret short sale share count. |
| `nasdaq_chicago_short_volume` | integer | FINRA/Nasdaq TRF Chicago short sale share count. |
| `adf_short_volume` | integer | FINRA Alternative Display Facility (ADF) short sale share count. |
| `orf_short_volume` | integer | FINRA Over-the-Counter Reporting Facility (ORF) short sale share count. |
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
| `id` | string | Unique corporate action identifier. |
| `symbol` | string | Stock ticker symbol. |
| `type` | string | Corporate action type (`dividend` or `split`). |
| `date` | string | Ex-dividend date, or the split's execution date. |
| `declaration_date` | string | Dividends: declaration date (`YYYY-MM-DD`). Null for splits. |
| `record_date` | string | Dividends: record date (`YYYY-MM-DD`). Null for splits. |
| `pay_date` | string | Dividends: payment date (`YYYY-MM-DD`). Null for splits. |
| `amount` | number | Dividends: cash payout per share. Null for splits. |
| `currency` | string | Dividends: payout currency code (e.g. `USD`). Null for splits. |
| `frequency` | integer | Dividends: payments a year (0 one-off). |
| `distribution` | string | Dividends: `recurring`, `special` and the like. |
| `split_from` | number | Splits: old share count denominator (e.g. `1` in a 4-for-1 split). Null for dividends. |
| `split_to` | number | Splits: new share count numerator (e.g. `4` in a 4-for-1 split). Null for dividends. |
| `split_type` | string | `forward_split`, `reverse_split` or `stock_dividend`. |
| `adjustment_factor` | number | What earlier prices are multiplied by for this action. |
