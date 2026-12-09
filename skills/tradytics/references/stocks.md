# Stocks

Derived [technicals](https://tradytics.com/learn/stock-market-data-api), short interest, short volume and corporate actions for US stocks.

## Technicals

`GET /stocks/technicals` (scope `market`)

A [technical rating](https://tradytics.com/learn/stock-market-data-api) with the signals, moving averages and oscillators behind it, and monthly seasonality through the latest session.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Ticker symbol, e.g. `AAPL`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Ticker. |
| `rating` | number | -1 (strong sell) to 1 (strong buy). |
| `signals[]` | array | `name` and `lean` (-1, 0 or 1). |
| `moving_averages[]` | array | `name`, `days`, `average` (`simple` or `exponential`), `value`, `price_above`. |
| `oscillators[]` | array | `name` (RSI, MFI, stochastic, CCI), `value`, `overbought` and `oversold` levels. |
| `macd, macd_signal, adx, atr` | number | MACD (12, 26, 9) and its signal line, ADX, average true range in dollars. |
| `seasonality[]` | array | `month`, `up_years`, `down_years`. |

Request: `GET https://tradytics.com/api/public/v1/stocks/technicals?symbol=AAPL&apiKey=YOUR_API_KEY`

## Short interest

`GET /stocks/short-interest` (scope `market`, cursor-paged)

[Short interest](https://tradytics.com/learn/tradytics-research-pages) at every FINRA settlement date, twice a month, newest first.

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

Request: `GET https://tradytics.com/api/public/v1/stocks/short-interest?symbol=AAPL&limit=5&apiKey=YOUR_API_KEY`

## Short volume

`GET /stocks/short-volume` (scope `market`, cursor-paged)

Daily [off-exchange short sale volume](https://tradytics.com/learn/dark-pool-volume-vs-short-volume) reported to FINRA, newest first.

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

Request: `GET https://tradytics.com/api/public/v1/stocks/short-volume?symbol=AAPL&limit=5&apiKey=YOUR_API_KEY`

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

Request: `GET https://tradytics.com/api/public/v1/stocks/corporate-actions?symbol=AAPL&limit=5&apiKey=YOUR_API_KEY`
