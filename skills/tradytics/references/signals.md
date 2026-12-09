# Signals

Live orders matching one of [eight tested flow patterns](https://tradytics.com/learn/tradytics-signal-patterns) validated across five years of real OPRA quotes, priced at the ask and tracked every five minutes with structured profit targets and time stops.

## List signals

`GET /signals` (scope `signals`, cursor-paged)

[Signals](https://tradytics.com/learn/tradytics-signals) newest first, today's live.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `source` | query | string | `open-vol-calls`, `morning-flow-calls`, `breadth-washout-calls`, `pre-earnings-calls`, `bear-bounce-puts`, `close-vol-calls`, `close-macro-calls` or `close-bear-puts`. |
| `symbol` | query | string | One ticker. |
| `status` | query | string | `open` or `settled`. |
| `date` | query | string | Fired on this session, `YYYY-MM-DD`. |
| `from` | query | string | First session, `YYYY-MM-DD`. |
| `to` | query | string | Last session, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 500. Default `50`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id, date, fired_at` | mixed | Id, session, and when it fired, UTC. |
| `source, pattern` | string | The pattern's id and name. |
| `symbol, contract` | string | The underlying and the contract the flow bought (OCC). |
| `type, strike, expiry` | mixed | `call` or `put`, strike, expiry. |
| `price, bid, ask` | number | The print's price and the NBBO at its second; the signal is bought at `ask`. |
| `premium_usd, size, open_interest` | integer | The order's premium, contracts, and open interest before today. |
| `iv, delta, spot` | number | IV and delta (decimals), and the stock's price. |
| `title, body` | string | The signal in a line and a paragraph. |
| `status` | string | `open` or `settled` (closed by its exit plan or settled at expiry). |
| `return, raw_return, best_return` | number | Blended exit-plan return, raw contract return, and peak mark so far against the ask, as decimals (0.25 is 25%). |
| `exit_reason, max_hold_days, exit_by` | mixed | Why a settled signal closed (`t2_hit`, `runner_be`, `time_stop`, `expired`), its max trading-day hold, and its scheduled exit date. |

Request: `GET https://tradytics.com/api/public/v1/signals?limit=10&apiKey=YOUR_API_KEY`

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
| `symbol, contract` | string | The underlying and the contract the flow bought (OCC). |
| `type, strike, expiry` | mixed | `call` or `put`, strike, expiry. |
| `price, bid, ask` | number | The print's price and the NBBO at its second; the signal is bought at `ask`. |
| `premium_usd, size, open_interest` | integer | The order's premium, contracts, and open interest before today. |
| `iv, delta, spot` | number | IV and delta (decimals), and the stock's price. |
| `title, body` | string | The signal in a line and a paragraph. |
| `status` | string | `open` or `settled` (closed by its exit plan or settled at expiry). |
| `return, raw_return, best_return` | number | Blended exit-plan return, raw contract return, and peak mark so far against the ask, as decimals (0.25 is 25%). |
| `exit_reason, max_hold_days, exit_by` | mixed | Why a settled signal closed (`t2_hit`, `runner_be`, `time_stop`, `expired`), its max trading-day hold, and its scheduled exit date. |
| `facts` | object | `days_to_expiry`, `out_of_the_money` (share of spot, negative in the money), `bid_ask_spread` (fraction of mid), `dollar_volume_20d_usd`, `max_hold_days`. |
| `prints[]` | array | The contract's prints and the underlying's flow in the 15 minutes before it fired: `role`, `time`, `symbol`, `type`, `strike`, `expiry`, `price`, `bid`, `ask`, `size`, `premium_usd`, `side` (`bought`, `sold` or `mid`), `sweep`, `open_interest`, `iv`. |
| `marks[]` | array | `time` and `value`: the NBBO mid every five minutes, then the exit or settlement price. |

Request: `GET https://tradytics.com/api/public/v1/signals/432?apiKey=YOUR_API_KEY`

## Signal performance

`GET /signals/performance` (scope `signals`)

[Each pattern's record](https://tradytics.com/learn/options-flow-signals-api) from every signal's latest mark, exit, or settlement, losers included, over the last 7, 30 and 90 days and all time.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `source` | query | string | `open-vol-calls`, `morning-flow-calls`, `breadth-washout-calls`, `pre-earnings-calls`, `bear-bounce-puts`, `close-vol-calls`, `close-macro-calls` or `close-bear-puts`. Omit to include every pattern and their combined results. |
| `window` | query | string | `7d`, `30d`, `90d` or `all`. Default each. |
| `status` | query | string | `open` or `settled`. Default both. |

| Field | Type | Description |
| --- | --- | --- |
| `source, pattern` | string | The pattern (`all` for every signal) and its name. |
| `window` | string | `7d`, `30d`, `90d` or `all`, by the day it fired. |
| `signals, settled` | integer | Signals, and how many have settled. |
| `win_rate` | number | Share with a gain, decimal. |
| `average_return, median_return, best_return, worst_return` | number | Blended returns against the ask, decimals. |

Request: `GET https://tradytics.com/api/public/v1/signals/performance?apiKey=YOUR_API_KEY`

## Market regime

`GET /signals/regime` (scope `signals`)

Current and prior session market volatility and trend regime used to gate and adapt Signals.

| Field | Type | Description |
| --- | --- | --- |
| `date` | string | Session date, `YYYY-MM-DD`. |
| `today` | object | Current session regime metrics and status. |
| `prior` | object | Prior completed session regime metrics and status. |

Request: `GET https://tradytics.com/api/public/v1/signals/regime?apiKey=YOUR_API_KEY`
