# Retail intelligence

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
| `symbol` | string | Stock ticker symbol. |
| `sector` | string | Company sector classification. |
| `net_usd` | number | Net directional exposure in USD (`long_usd - short_usd`). |
| `long_usd` | number | Total long dollar exposure in USD. |
| `short_usd` | number | Total short dollar exposure in USD. |
| `stock_net_usd` | number | Net directional share exposure in USD. |
| `options_net_usd` | number | Net directional options exposure in USD. |
| `calls_usd` | number | Total call dollar exposure in USD. |
| `puts_usd` | number | Total put dollar exposure in USD. |
| `traders` | integer | Distinct verified traders positioned in the ticker. |
| `positions[]` | array | Largest open or recent positions: `trader_id`, `alias`, `kind`, `contract`, `entry`, `value_usd`, `unrealized_pnl_usd`, `date`, `profitable`. |

## Top verified traders

`GET /crowd/traders` (scope `research`)

Top verified profitable traders ranked by realized plus unrealized P&L over the selected window.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `window` | query | string | `30d`, `90d` or `1y`. Default `30d`. |

| Field | Type | Description |
| --- | --- | --- |
| `trader_id` | string | Anonymized verified trader identifier. |
| `alias` | string | Anonymized display alias. |
| `style` | string | Inferred trading style label. |
| `equity_usd` | number | Verified account equity in USD. |
| `pnl_usd` | number | Total P&L over the selected window in USD. |
| `realized_pnl_usd` | number | Realized P&L over the selected window in USD. |
| `unrealized_pnl_usd` | number | Current unrealized P&L in USD. |
| `closed_trades` | integer | Completed round-trip trades in the window. |
| `wins` | integer | Winning closed trades in the window. |
| `open_positions` | integer | Current open positions count. |
| `since` | string | Start timestamp of the track record window, UTC. |
| `through` | string | End timestamp of the track record window, UTC. |
| `top_symbols[]` | array | Largest open tickers held by this trader. |

## Verified trader

`GET /crowd/traders/{id}` (scope `research`)

One anonymized verified trader with 30d/90d/1y records, open positions and recent activity.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `id` | path | string | Anonymized `trader_id`, e.g. `t_a1b2c3d4e5f6`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `trader_id` | string | Anonymized verified trader identifier. |
| `alias` | string | Anonymized display alias. |
| `style` | string | Inferred trading style label. |
| `equity_usd` | number | Verified account equity in USD. |
| `gross_usd` | number | Total gross open market exposure in USD. |
| `net_usd` | number | Net directional open exposure in USD. |
| `unrealized_pnl_usd` | number | Current unrealized P&L in USD. |
| `profitable` | boolean | Whether the trader meets the verified profitable threshold. |
| `record_30d` | object | 30-day track record (`pnl_usd`, `closed_trades`, `wins`, `since`, `through`). |
| `record_90d` | object | 90-day track record (`pnl_usd`, `closed_trades`, `wins`, `since`, `through`). |
| `record_1y` | object | 1-year track record (`pnl_usd`, `closed_trades`, `wins`, `since`, `through`). |
| `positions[]` | array | Open holdings: `symbol`, `kind`, `contract`, `quantity`, `entry`, `mark`, `value_usd`, `directional_value_usd`, `unrealized_pnl_usd`. |
| `activity[]` | array | Recent fills: `id`, `time`, `date`, `symbol`, `kind`, `contract`, `side`, `move`, `price`, `quantity`, `value_usd`. |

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
| `id` | string | Unique activity fill identifier. |
| `time` | string | Execution timestamp, ISO 8601 UTC. |
| `date` | string | New York trading session date (`YYYY-MM-DD`). |
| `symbol` | string | Underlying stock ticker symbol. |
| `kind` | string | Asset class (`stock` or `option`). |
| `contract` | string | Option contract label. Null for stock fills. |
| `option_type` | string | Option type (`call` or `put`). Null for stock fills. |
| `dte` | integer | Days to expiration at fill time. Null for stock fills. |
| `side` | string | Order side (`bought` or `sold`). |
| `bullish` | boolean | Whether the fill expresses a bullish directional lean. |
| `move` | string | Position action (`open`, `add`, `trim`, or `close`). |
| `price` | number | Execution price in USD. |
| `quantity` | number | Shares or option contracts filled. |
| `value_usd` | number | Dollar notional value of the fill in USD. |
| `trader_id` | string | Anonymized verified trader identifier. |
| `alias` | string | Anonymized trader display alias. |
| `style` | string | Trader style classification. |
| `profitable` | boolean | Whether the trader meets the verified profitable threshold. |
| `pnl_30d_usd` | number | Trader 30-day realized and unrealized P&L in USD. |
| `win_rate` | number | Trader historical win rate as a decimal (`0` to `1`). |
