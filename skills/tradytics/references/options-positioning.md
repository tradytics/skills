# Dealer positioning

[Dealer positioning](https://tradytics.com/learn/how-tradytics-models-dealer-positioning) modeled from signed aggressive options flow across US optionable stocks, ETFs and indices: strike and expiry exposure for [gamma](https://tradytics.com/learn/what-is-gamma-exposure-gex), delta, [vanna, charm](https://tradytics.com/learn/what-are-vanna-and-charm-exposure) and [vega](https://tradytics.com/learn/what-is-dealer-vega-exposure), spot-price [gamma profiles](https://tradytics.com/learn/what-is-a-gamma-profile), [0DTE gamma](https://tradytics.com/learn/what-is-0dte-gex), multi-session [positioning shifts](https://tradytics.com/learn/how-to-track-dealer-positioning-changes) and daily history.

## Dealer exposure

`GET /options/exposure` (scope `options`)

Modeled dealer [gamma](https://tradytics.com/learn/what-is-gamma-exposure-gex), delta, [vanna, charm](https://tradytics.com/learn/what-are-vanna-and-charm-exposure) and [vega](https://tradytics.com/learn/what-is-dealer-vega-exposure) exposure by strike or expiry, with key structural levels ([call wall, put wall](https://tradytics.com/learn/call-wall-and-put-wall), [gamma flip](https://tradytics.com/learn/what-is-the-gamma-flip) and [max pain](https://tradytics.com/learn/what-is-max-pain)). Gamma, vanna and charm measure dealer delta-hedging sensitivity to spot, volatility and time; delta tracks share hedge inventory; vega tracks dealer volatility exposure. Use `date` for a session's settled run, `at` for point-in-time replay, or `symbol=SPX&greek=gamma&dte=0` for 30-second SPX [0DTE GEX](https://tradytics.com/learn/what-is-0dte-gex).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `SPY`. Required. |
| `greek` | query | string | `gamma`, `delta`, `vanna`, `charm` or `vega`. See [vanna and charm exposure](https://tradytics.com/learn/what-are-vanna-and-charm-exposure) and [dealer vega exposure](https://tradytics.com/learn/what-is-dealer-vega-exposure). Default `gamma`. |
| `by` | query | string | `strike` or `expiry`. Default `strike`. |
| `expiry` | query | string | One expiry, `YYYY-MM-DD`. Default all. |
| `dte` | query | integer | Only expiries within this many days. `0` for same-day. |
| `at` | query | string | A moment, RFC 3339. Returns the latest run at or before it. |
| `date` | query | string | One session, `YYYY-MM-DD`. Returns the latest run for that session. |
| `limit` | query | integer | Rows to return, up to 1000. Omit to return all rows. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Underlying. |
| `time` | string | When the run was written, UTC. |
| `date` | string | The model's session. |
| `spot` | number | Index level used by the returned model run (`SPX`, `NDX`, `RUT`, `VIX`). |
| `spot_at` | string | UTC timestamp of the price used on 30-second SPX same-day gamma snapshots. |
| `greek` | string | Requested Greek: `gamma`, `delta`, `vanna`, `charm` or `vega`. |
| `unit` | string | `usd_per_1pct_move` (gamma), `shares` (delta), `usd_per_vol_point` (vanna and vega), `shares_per_day` (charm). |
| `model` | string | [Signed-flow dealer model summary](https://tradytics.com/learn/how-tradytics-models-dealer-positioning). |
| `total` | number | Net exposure across the full result, before pagination. |
| `levels` | object | `call_wall` and `put_wall` ([call and put walls](https://tradytics.com/learn/call-wall-and-put-wall): spot-sided open-interest gamma peaks), `major_positive` and `major_negative` (largest positive and most negative net dealer gamma strikes), `flip` ([gamma flip](https://tradytics.com/learn/what-is-the-gamma-flip) within 5% of spot), and `max_pain` ([max pain](https://tradytics.com/learn/what-is-max-pain) strike). |
| `rows[]` | array | Ordered by strike or expiry. Each row contains `strike`, `expiry`, `call`, `put` and `net` exposure. |
| `next_cursor` | string | Cursor for the next page of rows, pinned to this run. Present when paging. Null on the last page. |
| `next_url` | string | URL for the next page, without an API key. Present when paging. |

Request: `GET https://tradytics.com/api/public/v1/options/exposure?symbol=SPY&greek=gamma&dte=7&apiKey=YOUR_API_KEY`

## Gamma profile

`GET /options/exposure/profile` (scope `options`)

Total dealer [gamma profile](https://tradytics.com/learn/what-is-a-gamma-profile) evaluated across spot price levels from -5% to +5%, split into all expiries and near-term expiries (within 6 days). Maps how real dealer gamma shifts as price moves around the [gamma flip](https://tradytics.com/learn/what-is-the-gamma-flip), distinguishing stable [positive gamma from short-gamma fragility](https://tradytics.com/learn/positive-vs-negative-gamma).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `SPY`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Underlying. |
| `date` | string | Model session, `YYYY-MM-DD`. |
| `spot` | number | Index level at the grid midpoint (`SPX`, `NDX`, `RUT`, `VIX`). |
| `unit` | string | `usd_per_1pct_move`. |
| `near_term_dte` | integer | Maximum calendar DTE included in `near_term_usd` (`6`). |
| `flip` | number | Interpolated zero-gamma price across all expiries, or null if gamma stays one sign across the grid. |
| `near_term_flip` | number | Interpolated zero-gamma price across near-term expiries, or null. |
| `points[]` | array | 30 ascending spot price levels from -5% to +5%: `price`, `pct_from_spot`, `all_expiries_usd` and `near_term_usd`. |

Request: `GET https://tradytics.com/api/public/v1/options/exposure/profile?symbol=SPX&apiKey=YOUR_API_KEY`

## 0DTE gamma

`GET /options/exposure/0dte` (scope `options`)

Same-day ([0DTE](https://tradytics.com/learn/what-is-0dte-gex)) dealer gamma exposure by strike or as a 5-minute intraday timeline. `SPX` by strike uses the 30-second live dealer model with full structural levels and point-in-time `at` replay; `SPY`, `QQQ`, `IWM`, expiring stocks and intraday timelines aggregate same-day directional options flow.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `SPY`. Required. |
| `view` | query | string | `strikes` (exposure by strike and levels) or `timeline` (5-minute intraday cumulative buildup). Default `strikes`. |
| `date` | query | string | One session, `YYYY-MM-DD`. Default the latest session. |
| `at` | query | string | A moment, RFC 3339. Supported for `symbol=SPX` with `view=strikes`. |
| `strike` | query | number | Optional single-strike filter for `view=timeline`. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Underlying. |
| `date` | string | Session, `YYYY-MM-DD`. |
| `time` | string | Snapshot or latest print timestamp, UTC (`view=strikes`). |
| `spot` | number | Index level (`SPX`, `NDX`, `RUT`, `VIX`). |
| `spot_at` | string | UTC timestamp of the price used on 30-second SPX snapshots. |
| `view` | string | `strikes` or `timeline`. |
| `interval` | string | `5m` (`view=timeline`). |
| `strike` | number | Filtered strike (`view=timeline`), or null for all strikes. |
| `unit` | string | `usd_per_1pct_move`. |
| `total` | number | Net 0DTE dealer gamma across the session. |
| `levels` | object | Structural levels for `view=strikes`: `call_wall`, `put_wall`, `major_positive`, `major_negative` (plus `flip` and `max_pain` on SPX). |
| `rows[]` | array | By-strike breakdown (`view=strikes`): `strike`, `call`, `put` and `net`. |
| `points[]` | array | 5-minute buckets (`view=timeline`): `time`, `call_gamma_usd`, `put_gamma_usd`, `net_gamma_usd` and `cumulative_gamma_usd`. |

Request: `GET https://tradytics.com/api/public/v1/options/exposure/0dte?symbol=SPY&view=strikes&apiKey=YOUR_API_KEY`

## Exposure changes

`GET /options/exposure/changes` (scope `options`)

Strike-by-strike or expiry-by-expiry shifts in [dealer positioning](https://tradytics.com/learn/how-to-track-dealer-positioning-changes) over 1 session (`1d`), 1 week (`1w`) or 2 weeks (`2w`) across gamma, delta, vanna, charm and vega. Surfaces where dealers are building or unwinding [walls](https://tradytics.com/learn/call-wall-and-put-wall) and hedging exposure ahead of expiration or catalysts.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `SPY`. Required. |
| `greek` | query | string | `gamma`, `delta`, `vanna`, `charm` or `vega`. See [vanna and charm exposure](https://tradytics.com/learn/what-are-vanna-and-charm-exposure) and [dealer vega exposure](https://tradytics.com/learn/what-is-dealer-vega-exposure). Default `gamma`. |
| `period` | query | string | Lookback window: `1d` (1 session), `1w` (1 week) or `2w` (2 weeks). Default `1d`. |
| `by` | query | string | `strike` or `expiry`. Default `strike`. |
| `expiry` | query | string | One expiry, `YYYY-MM-DD`. Default all. |
| `dte` | query | integer | Only expiries within this many days. `0` for same-day. |
| `limit` | query | integer | Rows to return, up to 1000. Omit to return all rows. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Underlying. |
| `greek` | string | Requested Greek. |
| `unit` | string | Units matching `/options/exposure`. |
| `period` | string | Lookback window (`1d`, `1w` or `2w`). |
| `current_time, current_date` | string | Latest model run timestamp (UTC) and session date. |
| `previous_time, previous_date` | string | Comparison model run timestamp (UTC) and session date. |
| `current_total, previous_total, change_total` | number | Full unpaged net exposure now, at the prior snapshot, and the difference. |
| `rows[]` | array | Ordered by strike or expiry: `strike`, `expiry`, `current_call`, `current_put`, `current_net`, `previous_net`, `change_call`, `change_put` and `change_net`. |
| `next_cursor` | string | Cursor for the next page of rows, pinned to `current_time`. Present when paging. |
| `next_url` | string | URL for the next page, without an API key. Present when paging. |

Request: `GET https://tradytics.com/api/public/v1/options/exposure/changes?symbol=SPY&greek=gamma&period=1d&limit=10&apiKey=YOUR_API_KEY`

## Exposure history

`GET /options/exposure/history` (scope `options`, cursor-paged)

Daily dealer net delta, [net gamma](https://tradytics.com/learn/what-is-gamma-exposure-gex), [net vanna and net charm](https://tradytics.com/learn/what-are-vanna-and-charm-exposure) totals by session, oldest first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `SPY`. Required. |
| `from` | query | string | Start: `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | End: `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `limit` | query | integer | Rows to return, up to 1000. Omit to return all rows. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `date` | string | Session, `YYYY-MM-DD`. |
| `net_delta` | integer | Dealer net delta across all expiries, shares. |
| `net_gamma_usd` | integer | Dealer net gamma across all expiries, dollars of delta per 1% move. |
| `net_vanna_usd` | integer | Dealer net vanna across all expiries, dollars of delta per 1 vol point. |
| `net_charm` | integer | Dealer net charm across all expiries, shares per day. |

Request: `GET https://tradytics.com/api/public/v1/options/exposure/history?symbol=SPY&from=2026-10-01&apiKey=YOUR_API_KEY`
