# Crowd

Live brokerage-verified positioning, top verified traders, single-trader books and trade activity from funded Tradytics accounts, split by all verified traders and profitable traders.

## Crowd positioning

`GET /crowd/positioning` (scope `research`, cursor-paged)

Ticker-level net, long and short positioning across brokerage-verified Tradytics traders, largest gross exposure first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `scope` | query | string | `all` (all open positions) or `recent` (last 5 trading days). Default `all`. |
| `profitable_only` | query | boolean | Only verified profitable traders. Pass `false` for all verified traders. Default `true`. |
| `symbol` | query | string | Comma-separated tickers. Omit for every ticker on the heatmap. |
| `limit` | query | integer | Rows per page, up to 500. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol, sector` | string | Ticker and sector. |
| `net_usd, long_usd, short_usd` | number | Net, long and short directional exposure in USD. |
| `stock_net_usd, options_net_usd` | number | Net exposure split between shares and options, USD. |
| `calls_usd, puts_usd` | number | Total call and put dollar exposure, USD. |
| `traders` | integer | Distinct verified traders positioned in the ticker. |
| `positions[]` | array | Largest open or recent positions: `trader_id`, `alias`, `kind`, `contract`, `entry`, `value_usd`, `unrealized_pnl_usd`, `date`, `profitable`. |

Request: `GET https://tradytics.com/api/public/v1/crowd/positioning?limit=10&apiKey=YOUR_API_KEY`

## Top verified traders

`GET /crowd/traders` (scope `research`)

Top verified profitable traders ranked by realized plus unrealized P&L over the selected window.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `window` | query | string | `30d`, `90d` or `1y`. Default `30d`. |

| Field | Type | Description |
| --- | --- | --- |
| `trader_id, alias, style` | string | Anonymized trader id, alias and trading style. |
| `equity_usd, pnl_usd, realized_pnl_usd, unrealized_pnl_usd` | number | Account equity and window P&L breakdown, USD. |
| `closed_trades, wins, open_positions` | integer | Completed trades, winning trades and current open positions. |
| `since, through` | string | Record window timestamps, UTC. |
| `top_symbols[]` | array | Largest open tickers held by this trader. |

Request: `GET https://tradytics.com/api/public/v1/crowd/traders?window=30d&apiKey=YOUR_API_KEY`

## Verified trader

`GET /crowd/traders/{id}` (scope `research`)

One anonymized verified trader with 30d/90d/1y records, open positions and recent activity.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `id` | path | string | Anonymized `trader_id`, e.g. `t_a1b2c3d4e5f6`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `trader_id, alias, style` | string | Anonymized trader id, alias and style. |
| `equity_usd, gross_usd, net_usd, unrealized_pnl_usd` | number | Account equity, open gross/net book and unrealized P&L, USD. |
| `profitable` | boolean | Whether the trader meets the verified profitable threshold. |
| `record_30d, record_90d, record_1y` | object | `pnl_usd`, `closed_trades`, `wins`, `since`, `through` per window. |
| `positions[]` | array | Open holdings: `symbol`, `kind`, `contract`, `quantity`, `entry`, `mark`, `value_usd`, `directional_value_usd`, `unrealized_pnl_usd`. |
| `activity[]` | array | Recent fills: `id`, `time`, `date`, `symbol`, `kind`, `contract`, `side`, `move`, `price`, `quantity`, `value_usd`. |

Request: `GET https://tradytics.com/api/public/v1/crowd/traders/{id}?apiKey=YOUR_API_KEY`

## Crowd activity tape

`GET /crowd/activity` (scope `research`, cursor-paged)

Recent stock and option trades executed by verified Tradytics traders, newest first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Comma-separated tickers. Default every symbol. |
| `profitable_only` | query | boolean | Only verified profitable traders. Pass `false` for all verified traders. Default `true`. |
| `limit` | query | integer | Rows per page, up to 500. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id, time, date` | mixed | Activity id, timestamp UTC and New York session date. |
| `symbol, kind, contract, option_type, dte` | mixed | Ticker, `stock` or `option`, contract label, `call`/`put` and days to expiry. |
| `side, bullish, move` | mixed | `bought` or `sold`, directional lean and action (`open`, `add`, `trim`, `close`). |
| `price, quantity, value_usd` | number | Execution price, size and dollar notional. |
| `trader_id, alias, style, profitable, pnl_30d_usd, win_rate` | mixed | Anonymized trader metadata and 30d track record. |

Request: `GET https://tradytics.com/api/public/v1/crowd/activity?limit=10&apiKey=YOUR_API_KEY`
