# Stock perpetuals

New to perpetuals? A stock perpetual is a contract that tracks a stock's price, has no expiration date and carries funding and liquidation risk. Read [what one is](https://tradytics.com/learn/stock-perpetuals-explained) and [how it differs from options and shares](https://tradytics.com/learn/stock-perps-vs-options-vs-shares). Stock perpetual trades and positions from profitable traders, and each market's mark and funding. A trader is counted with positive 30-day stock-perp PnL after fees, at least 5 completed positions and under 60% resting fills; market makers and high-frequency bots are left out. Today is Pro only: Pro reads today's prints live, and other plans read the latest completed New York session, so a date of today or later answers `403 plan_required`. Prices are dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`.

## Markets

`GET /perps/markets` (scope `perps`)

Each stock perpetual market traded in the session, largest value first, with its opening and adding prints, their value bought and sold, and the traders behind them.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `date` | query | string | One New York session, `YYYY-MM-DD`. Today and later need Pro. Default: today live on Pro, else the latest completed session. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol, name` | string | Ticker and name. |
| `kind` | string | `stock`, `intl` (listed outside the US), `private` (pre-IPO) or `index`. |
| `prints` | integer | Opening and adding prints in the session. |
| `value_usd, bought_usd, sold_usd` | number | Their value (fill size times fill price, not profit): all, bought and sold. |
| `wallets` | integer | Distinct traders behind them. |

Request: `GET https://tradytics.com/api/public/v1/perps/markets?apiKey=YOUR_API_KEY`

## Market

`GET /perps/markets/{symbol}` (scope `perps`)

One market's session totals with its latest mark, open interest and hourly funding. `404` when no stock perpetual is listed for the ticker.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | path | string | Ticker, e.g. `NVDA`. Required. |
| `date` | query | string | One New York session, `YYYY-MM-DD`. Today and later need Pro. Default: today live on Pro, else the latest completed session. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol, name` | string | Ticker and name. |
| `kind` | string | `stock`, `intl` (listed outside the US), `private` (pre-IPO) or `index`. |
| `prints` | integer | Opening and adding prints in the session. |
| `value_usd, bought_usd, sold_usd` | number | Their value (fill size times fill price, not profit): all, bought and sold. |
| `wallets` | integer | Distinct traders behind them. |
| `date` | string | The session. |
| `price_unit` | string | `share` (dollars per share) or `valuation_bn` (billions of dollars of company valuation): the unit of `price`, `mark` and `entry`. |
| `mark` | number | Latest mark. Dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`. |
| `open_interest_usd` | number | Latest open interest, USD. |
| `funding` | number | Latest hourly funding rate, decimal; positive: longs pay shorts. |
| `mark_at` | string | When mark, open interest and funding were read, UTC. |

Request: `GET https://tradytics.com/api/public/v1/perps/markets/NVDA?apiKey=YOUR_API_KEY`

## Prints

`GET /perps/prints` (scope `perps`, cursor-paged)

Opening and adding prints, newest first. A print is one order group, a sweep or a TWAP, of $5,000 or more ($1,000 for some traders).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | One ticker. Default every market. |
| `date` | query | string | One New York session, `YYYY-MM-DD`. Today and later need Pro. Default: today live on Pro, else the latest completed session. |
| `side` | query | string | `bought` or `sold`. Default both. |
| `limit` | query | integer | Rows per page, up to 200. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Print id; ids rise as prints are written. |
| `time` | string | When it printed, UTC. |
| `symbol, name` | string | Ticker and name. |
| `kind` | string | `stock`, `intl`, `private` or `index`. |
| `side` | string | `bought` or `sold`. |
| `action` | string | `open` (a new position) or `add` (a larger one). |
| `role` | string | `taker` (orders crossing the book, grouped) or `twap`. |
| `price` | number | Fill price: the size-weighted price of its fills. Dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`. |
| `price_unit` | string | `share` (dollars per share) or `valuation_bn` (billions of dollars of company valuation): the unit of `price`, `mark` and `entry`. |
| `size` | number | Units filled. |
| `value_usd` | number | Size times fill price (notional), not profit. |
| `position_before, position_after` | number | The trader's position in units before and after; negative is short. |
| `entry` | number | The position's entry price after the print. Dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`. |
| `leverage` | number | The position's leverage; null when unknown. |
| `orders` | integer | Orders in the group. |
| `wallet` | string | The trader's on-chain address (pseudonymous). |

Request: `GET https://tradytics.com/api/public/v1/perps/prints?symbol=NVDA&limit=5&apiKey=YOUR_API_KEY`
