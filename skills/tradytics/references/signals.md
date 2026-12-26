# Signals

Track tested [options flow patterns](https://tradytics.com/learn/tradytics-signal-patterns) from entry through partial exits and time limits. Filter by origin to separate live signals from historical replays. The [AI Fund](https://tradytics.com/docs/fund) selects and sizes a subset of these trades.

## List signals

`GET /signals` (scope `signals`, cursor-paged)

[Signals](https://tradytics.com/learn/tradytics-signals) newest first: today's live on paid plans and x402, or previous completed sessions on Free.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `source` | query | string | `open-vol-calls`, `morning-flow-calls`, `repeat-flow-calls`, `breadth-washout-calls`, `pre-earnings-calls`, `bear-bounce-puts`, `close-vol-calls`, `close-macro-calls` or `close-bear-puts`. |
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
| `id` | integer | Unique signal identifier. |
| `date` | string | New York session date when the signal fired (`YYYY-MM-DD`). |
| `fired_at` | string | Timestamp when the signal fired, ISO 8601 UTC. |
| `source` | string | Signal pattern slug identifier. |
| `pattern` | string | Human-readable signal pattern name. |
| `origin` | string | `live` (published in real time) or `backtest` (historical real-quote replay). |
| `symbol` | string | Underlying stock ticker symbol. |
| `contract` | string | OCC contract symbol bought by the triggering options flow. |
| `type` | string | Option type (`call` or `put`). |
| `strike` | number | Contract strike price in USD. |
| `expiry` | string | Contract expiration date (`YYYY-MM-DD`). |
| `mid` | number | Contract midpoint price when the signal fired. |
| `price` | number | OPRA execution price when the signal fired (Plus, Pro and Enterprise). |
| `bid` | number | OPRA bid price when the signal fired (Plus, Pro and Enterprise). |
| `ask` | number | OPRA ask price when the signal fired (Plus, Pro and Enterprise). |
| `spot` | number | Underlying stock price when the signal fired (Pro and Enterprise, plus indices on all plans). |
| `premium_usd` | integer | Triggering order premium in USD (execution notional on Plus, Pro and Enterprise; midpoint on derived tiers). |
| `size` | integer | Number of option contracts in the triggering order. |
| `open_interest` | integer | Contract open interest before the session. |
| `iv` | number | Implied volatility at signal time, decimal. |
| `delta` | number | Option delta at signal time, decimal. |
| `title` | string | One-line signal headline. |
| `body` | string | Concise paragraph explaining the signal setup. |
| `status` | string | `open` or `settled` (closed by its exit plan or settled at expiry). |
| `return` | number | Blended exit-plan return from entry, decimal (`0.25` is 25%). |
| `raw_return` | number | Raw unblended contract return from entry, decimal. |
| `best_return` | number | Peak return mark reached since entry, decimal. |
| `exit_reason` | string | Reason a settled signal closed (`t2_hit`, `runner_be`, `time_stop`, or `expired`). Null while open. |
| `max_hold_days` | integer | Maximum scheduled holding window in trading days. |
| `exit_by` | string | Scheduled time-stop exit date (`YYYY-MM-DD`). |

## Signal

`GET /signals/{id}` (scope `signals`)

One signal with its contract context, the prints behind it and every five-minute mark.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `id` | path | integer | A signal's `id`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Unique signal identifier. |
| `date` | string | New York session date when the signal fired (`YYYY-MM-DD`). |
| `fired_at` | string | Timestamp when the signal fired, ISO 8601 UTC. |
| `source` | string | Signal pattern slug identifier. |
| `pattern` | string | Human-readable signal pattern name. |
| `origin` | string | `live` (published in real time) or `backtest` (historical real-quote replay). |
| `symbol` | string | Underlying stock ticker symbol. |
| `contract` | string | OCC contract symbol bought by the triggering options flow. |
| `type` | string | Option type (`call` or `put`). |
| `strike` | number | Contract strike price in USD. |
| `expiry` | string | Contract expiration date (`YYYY-MM-DD`). |
| `mid` | number | Contract midpoint price when the signal fired. |
| `price` | number | OPRA execution price when the signal fired (Plus, Pro and Enterprise). |
| `bid` | number | OPRA bid price when the signal fired (Plus, Pro and Enterprise). |
| `ask` | number | OPRA ask price when the signal fired (Plus, Pro and Enterprise). |
| `spot` | number | Underlying stock price when the signal fired (Pro and Enterprise, plus indices on all plans). |
| `premium_usd` | integer | Triggering order premium in USD (execution notional on Plus, Pro and Enterprise; midpoint on derived tiers). |
| `size` | integer | Number of option contracts in the triggering order. |
| `open_interest` | integer | Contract open interest before the session. |
| `iv` | number | Implied volatility at signal time, decimal. |
| `delta` | number | Option delta at signal time, decimal. |
| `title` | string | One-line signal headline. |
| `body` | string | Concise paragraph explaining the signal setup. |
| `status` | string | `open` or `settled` (closed by its exit plan or settled at expiry). |
| `return` | number | Blended exit-plan return from entry, decimal (`0.25` is 25%). |
| `raw_return` | number | Raw unblended contract return from entry, decimal. |
| `best_return` | number | Peak return mark reached since entry, decimal. |
| `exit_reason` | string | Reason a settled signal closed (`t2_hit`, `runner_be`, `time_stop`, or `expired`). Null while open. |
| `max_hold_days` | integer | Maximum scheduled holding window in trading days. |
| `exit_by` | string | Scheduled time-stop exit date (`YYYY-MM-DD`). |
| `facts` | object | `days_to_expiry`, `out_of_the_money` (exact on Pro, Enterprise and indices; rounded to nearest 0.5% on derived tiers), `bid_ask_spread` (Plus, Pro and Enterprise), `dollar_volume_20d_usd`, `max_hold_days`. |
| `prints[]` | array | The contract's prints and the underlying's flow in the 15 minutes before it fired: `role`, `time`, `symbol`, `type`, `strike`, `expiry`, `mid`, `size`, `premium_usd`, `side` (`bought`, `sold` or `mid`), `sweep`, `open_interest`, `iv` (plus `price`, `bid`, `ask` on Plus, Pro and Enterprise). |
| `marks[]` | array | `time` and `value`: the midpoint mark every five minutes, then the exit or settlement price. |

## Signal performance

`GET /signals/performance` (scope `signals`)

Full [pattern performance record](https://tradytics.com/learn/options-flow-signals-api) across 7d, 30d, 90d and all-time windows based on each signal's latest mark, exit or settlement.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `source` | query | string | `open-vol-calls`, `morning-flow-calls`, `repeat-flow-calls`, `breadth-washout-calls`, `pre-earnings-calls`, `bear-bounce-puts`, `close-vol-calls`, `close-macro-calls` or `close-bear-puts`. Omit to include every pattern and their combined results. |
| `window` | query | string | `7d`, `30d`, `90d` or `all`. Default each. |
| `status` | query | string | `open` or `settled`. Default both. |
| `origin` | query | string | `live` (published in real time) or `backtest` (historical real-quote replay). |

| Field | Type | Description |
| --- | --- | --- |
| `source` | string | Signal pattern slug (`all` for combined results). |
| `pattern` | string | Human-readable pattern name. |
| `window` | string | `7d`, `30d`, `90d` or `all`, by the day it fired. |
| `signals` | integer | Total signals fired in the window. |
| `settled` | integer | Number of signals that have settled. |
| `win_rate` | number | Share with a gain, decimal. |
| `average_return` | number | Mean blended return from entry, decimal. |
| `median_return` | number | Median blended return from entry, decimal. |
| `best_return` | number | Highest blended return in the window, decimal. |
| `worst_return` | number | Lowest blended return in the window, decimal. |
