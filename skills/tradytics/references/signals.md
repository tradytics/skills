# Signals

Live options flow orders matching [tested flow patterns](https://tradytics.com/learn/tradytics-signal-patterns), powered by real-time pricing and tracked every five minutes with structured profit targets and time stops.

## List signals

`GET /signals` (scope `signals`, cursor-paged)

[Signals](https://tradytics.com/learn/tradytics-signals) newest first, today's live.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `source` | query | string | `open-vol-calls`, `morning-flow-calls`, `breadth-washout-calls`, `pre-earnings-calls`, `bear-bounce-puts`, `close-vol-calls`, `close-macro-calls` or `close-bear-puts`. |
| `symbol` | query | string | One ticker. |
| `status` | query | string | `open` or `settled`. |
| `origin` | query | string | `live` (published in real time) or `backtest` (historical real-quote replay). |
| `date` | query | string | Fired on this session, `YYYY-MM-DD`. |
| `from` | query | string | First session, `YYYY-MM-DD`. |
| `to` | query | string | Last session, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 500. Default `50`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id, date, fired_at` | mixed | Id, session, and when it fired, UTC. |
| `source, pattern` | string | The pattern's id and name. |
| `origin` | string | `live` (published in real time) or `backtest` (historical real-quote replay). |
| `symbol, contract` | string | The underlying and the contract the flow bought (OCC). |
| `type, strike, expiry` | mixed | `call` or `put`, strike, expiry. |
| `mid` | number | Contract midpoint price when the signal fired. |
| `price, bid, ask` | number | OPRA execution price, bid and ask when the signal fired (Plus, Pro and Enterprise). |
| `spot` | number | Underlying stock price when the signal fired (Pro and Enterprise, plus indices on all plans). |
| `premium_usd, size, open_interest` | integer | The order's premium (execution notional on Plus, Pro and Enterprise; midpoint on derived tiers), contracts, and open interest before today. |
| `iv, delta` | number | IV and delta (decimals). |
| `title, body` | string | The signal in a line and a paragraph. |
| `status` | string | `open` or `settled` (closed by its exit plan or settled at expiry). |
| `return, raw_return, best_return` | number | Blended exit-plan return, raw contract return, and peak mark so far from entry, as decimals (0.25 is 25%). |
| `exit_reason, max_hold_days, exit_by` | mixed | Why a settled signal closed (`t2_hit`, `runner_be`, `time_stop`, `expired`), its max trading-day hold, and its scheduled exit date. |

## Signal

`GET /signals/{id}` (scope `signals`)

One signal with its contract context, the prints behind it and every five-minute mark.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `id` | path | integer | A signal's `id`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `id, date, fired_at` | mixed | Id, session, and when it fired, UTC. |
| `source, pattern` | string | The pattern's id and name. |
| `origin` | string | `live` (published in real time) or `backtest` (historical real-quote replay). |
| `symbol, contract` | string | The underlying and the contract the flow bought (OCC). |
| `type, strike, expiry` | mixed | `call` or `put`, strike, expiry. |
| `mid` | number | Contract midpoint price when the signal fired. |
| `price, bid, ask` | number | OPRA execution price, bid and ask when the signal fired (Plus, Pro and Enterprise). |
| `spot` | number | Underlying stock price when the signal fired (Pro and Enterprise, plus indices on all plans). |
| `premium_usd, size, open_interest` | integer | The order's premium (execution notional on Plus, Pro and Enterprise; midpoint on derived tiers), contracts, and open interest before today. |
| `iv, delta` | number | IV and delta (decimals). |
| `title, body` | string | The signal in a line and a paragraph. |
| `status` | string | `open` or `settled` (closed by its exit plan or settled at expiry). |
| `return, raw_return, best_return` | number | Blended exit-plan return, raw contract return, and peak mark so far from entry, as decimals (0.25 is 25%). |
| `exit_reason, max_hold_days, exit_by` | mixed | Why a settled signal closed (`t2_hit`, `runner_be`, `time_stop`, `expired`), its max trading-day hold, and its scheduled exit date. |
| `facts` | object | `days_to_expiry`, `out_of_the_money` (exact on Pro, Enterprise and indices; rounded to nearest 0.5% on derived tiers), `bid_ask_spread` (Plus, Pro and Enterprise), `dollar_volume_20d_usd`, `max_hold_days`. |
| `prints[]` | array | The contract's prints and the underlying's flow in the 15 minutes before it fired: `role`, `time`, `symbol`, `type`, `strike`, `expiry`, `mid`, `size`, `premium_usd`, `side` (`bought`, `sold` or `mid`), `sweep`, `open_interest`, `iv` (plus `price`, `bid`, `ask` on Plus, Pro and Enterprise). |
| `marks[]` | array | `time` and `value`: the midpoint mark every five minutes, then the exit or settlement price. |

## Signal performance

`GET /signals/performance` (scope `signals`)

Full [pattern performance record](https://tradytics.com/learn/options-flow-signals-api) across 7d, 30d, 90d and all-time windows based on each signal's latest mark, exit or settlement.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `source` | query | string | `open-vol-calls`, `morning-flow-calls`, `breadth-washout-calls`, `pre-earnings-calls`, `bear-bounce-puts`, `close-vol-calls`, `close-macro-calls` or `close-bear-puts`. Omit to include every pattern and their combined results. |
| `window` | query | string | `7d`, `30d`, `90d` or `all`. Default each. |
| `status` | query | string | `open` or `settled`. Default both. |
| `origin` | query | string | `live` (published in real time) or `backtest` (historical real-quote replay). |

| Field | Type | Description |
| --- | --- | --- |
| `source, pattern` | string | The pattern (`all` for every signal) and its name. |
| `window` | string | `7d`, `30d`, `90d` or `all`, by the day it fired. |
| `signals, settled` | integer | Signals, and how many have settled. |
| `win_rate` | number | Share with a gain, decimal. |
| `average_return, median_return, best_return, worst_return` | number | Blended returns from entry, decimals. |
