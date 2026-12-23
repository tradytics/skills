# Stock perpetuals

Live and historical [stock perpetual](https://tradytics.com/learn/stock-perpetuals-explained) trades, open exposure, top trader rankings, mark prices and hourly funding across US stocks, international listings, indices and pre-IPO markets. Flow and positioning focus on verified profitable traders with active directional fills. See [how stock perpetuals compare to options and shares](https://tradytics.com/learn/stock-perps-vs-options-vs-shares).

## Markets

`GET /perps/markets` (scope `perps`)

Each stock perpetual market traded in the session, largest value first, with its opening and adding prints, their value bought and sold, and the traders behind them.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `date` | query | string | One New York session, `YYYY-MM-DD`. Defaults to the latest available session. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Stock perpetual ticker symbol. |
| `name` | string | Company or market display name. |
| `kind` | string | `stock`, `intl` (listed outside the US), `private` (pre-IPO) or `index`. |
| `prints` | integer | Opening and adding prints in the session. |
| `value_usd` | number | Total notional traded (fill size times fill price) in USD. |
| `bought_usd` | number | Total buy-side notional traded in USD. |
| `sold_usd` | number | Total sell-side notional traded in USD. |
| `wallets` | integer | Distinct traders behind them. |

## Market

`GET /perps/markets/{symbol}` (scope `perps`)

One market's session totals with its latest mark price, open interest and hourly funding rate.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | path | string | Ticker, e.g. `NVDA`. Required. |
| `date` | query | string | One New York session, `YYYY-MM-DD`. Defaults to the latest available session. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Stock perpetual ticker symbol. |
| `name` | string | Company or market display name. |
| `kind` | string | `stock`, `intl` (listed outside the US), `private` (pre-IPO) or `index`. |
| `prints` | integer | Opening and adding prints in the session. |
| `value_usd` | number | Total notional traded (fill size times fill price) in USD. |
| `bought_usd` | number | Total buy-side notional traded in USD. |
| `sold_usd` | number | Total sell-side notional traded in USD. |
| `wallets` | integer | Distinct traders behind them. |
| `date` | string | The session. |
| `price_unit` | string | `share` (dollars per share) or `valuation_bn` (billions of dollars of company valuation): the unit of `price`, `mark` and `entry`. |
| `mark` | number | Latest mark. Dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`. |
| `open_interest_usd` | number | Latest open interest, USD. |
| `funding` | number | Latest hourly funding rate, decimal; positive: longs pay shorts. |
| `mark_at` | string | When mark, open interest and funding were read, UTC. |

## Prints

`GET /perps/prints` (scope `perps`, cursor-paged)

Opening and adding prints, newest first. A print is one order group, a sweep or a TWAP, of $5,000 or more ($1,000 for some traders).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | One ticker. Default every market. |
| `date` | query | string | One New York session, `YYYY-MM-DD`. Defaults to the latest available session. |
| `side` | query | string | `bought` or `sold`. Default both. |
| `limit` | query | integer | Rows per page, up to 200. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Print id; ids rise as prints are written. |
| `time` | string | When it printed, UTC. |
| `symbol` | string | Stock perpetual ticker symbol. |
| `name` | string | Company or market display name. |
| `kind` | string | `stock`, `intl`, `private` or `index`. |
| `side` | string | `bought` or `sold`. |
| `action` | string | `open` (a new position) or `add` (a larger one). |
| `role` | string | `taker` (orders crossing the book, grouped) or `twap`. |
| `price` | number | Fill price: the size-weighted price of its fills. Dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`. |
| `price_unit` | string | `share` (dollars per share) or `valuation_bn` (billions of dollars of company valuation): the unit of `price`, `mark` and `entry`. |
| `size` | number | Units filled. |
| `value_usd` | number | Size times fill price (notional), not profit. |
| `position_before` | number | Trader position size in units before the print (negative is short). |
| `position_after` | number | Trader position size in units after the print (negative is short). |
| `entry` | number | The position's entry price after the print. Dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`. |
| `leverage` | number | Position leverage multiplier. |
| `orders` | integer | Orders in the group. |
| `wallet` | string | The trader's on-chain address (pseudonymous). |

## Live positioning

`GET /perps/positioning` (scope `perps`)

Current marked open exposure across profitable stock perpetual traders with verified 30-day ticker records, largest gross notional first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | One ticker. Default every market. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Stock perpetual ticker symbol. |
| `sector` | string | Company sector classification. |
| `long_usd` | number | Marked long open exposure in USD. |
| `short_usd` | number | Marked short open exposure in USD. |
| `net_usd` | number | Marked net open exposure (`long_usd - short_usd`) in USD. |
| `wallets` | integer | Verified profitable wallets with open exposure. |
| `unverified_wallets` | integer | Additional active wallets not yet meeting the verified threshold. |
| `positions[]` | array | Up to 5 largest open positions: `wallet`, `price_unit` (`share` or `valuation_bn`), `value_usd` (signed directional notional), `entry` (Dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`.). |

## Top wallets

`GET /perps/wallets` (scope `perps`, cursor-paged)

Top profitable stock perpetual traders ranked by 30-day realized PnL after fees.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `limit` | query | integer | Rows per page, up to 100. Default `25`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `wallet` | string | The trader's on-chain address (pseudonymous). |
| `pnl_30d_usd` | number | 30-day realized PnL after fees in USD. |
| `volume_30d_usd` | number | 30-day traded notional volume in USD. |
| `rating` | number | Composite trader rating score. |
| `closed_positions` | integer | Completed positions in the 30-day window. |
| `wins` | integer | Profitable completed positions in the 30-day window. |
| `win_rate` | number | Profitable share of completed positions, decimal. |
| `since` | string | Start timestamp of the 30-day record window, ISO 8601 UTC. |
| `through` | string | End timestamp of the 30-day record window, ISO 8601 UTC. |

## Wallet profile

`GET /perps/wallets/{wallet}` (scope `perps`)

One stock perpetual trader's 30-day record, open positions valued at latest mark, and recent prints.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `wallet` | path | string | The trader's 42-character `0x` wallet address. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `wallet` | string | The trader's on-chain address (pseudonymous). |
| `record` | object | `label`, `account_value_usd`, `pnl_30d_usd`, `volume_30d_usd`, `fills_30d`, `closed_positions`, `wins`, `win_rate`, `maker_share`, `median_hold_seconds`, `stats_from`, `updated_at`. |
| `positions[]` | array | Open stock perpetual positions: `symbol`, `name`, `kind`, `price_unit` (`share` or `valuation_bn`), `size`, `entry` (Dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`.), `mark` (Dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`.), `leverage`, `liquidation_price`, `margin_usd`, `value_usd`, `unrealized_pnl_usd`, `updated_at`. |
| `activity[]` | array | Latest stock perpetual prints: `id`, `time`, `symbol`, `name`, `kind`, `price_unit` (`share` or `valuation_bn`), `role`, `side`, `action`, `price` (Dollars per share, or billions of dollars of company valuation when `price_unit` is `valuation_bn`.), `size`, `value_usd`, `position_before`, `position_after`. |
