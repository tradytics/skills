# Options flow

Smart-aggregated [options flow](https://tradytics.com/learn/what-is-options-flow) as it happens and back to 2022-01-03: multi-fill sweeps and splits ($25K+) stitched across US options exchanges to surface institutional activity, plus summaries by time, name, strike and unusual contract. Reconstructed sessions through 2025-03-28 have no open interest or opening flag. Midpoint valuation and inferred side are available from 2022-03-07 where quotes are available.

## Options flow

`GET /options/flow` (scope `options`, cursor-paged)

Smart-aggregated [options flow](https://tradytics.com/learn/tradytics-clean-options-flow) (multi-fill sweeps and splits), newest first: the live session by default, one session with `date`, or a range since 2022-01-03. Pass `since` to poll the live session, oldest first. Single-leg fills and cancelled trades are filtered out to focus on institutional urgency. Missing historic quote and open interest fields are null.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlyings, comma separated, e.g. `NVDA,AMD`. Default all. |
| `date` | query | string | One session, `YYYY-MM-DD`, as it closed. |
| `from` | query | string | Start: `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | End: `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `since` | query | integer | Only orders after this `id`, oldest first. |
| `type` | query | string | `call` or `put`. |
| `kind` | query | string | `sweep` or `split`. |
| `side` | query | string | `bought`, `sold` or `mid`. |
| `min_premium` | query | integer | Minimum midpoint premium, USD. Default `0`. |
| `expiry` | query | string | One expiry, `YYYY-MM-DD`. |
| `dte` | query | integer | Only contracts expiring within this many days; `0` for [same-day](https://tradytics.com/learn/what-are-0dte-options). |
| `contract` | query | string | One contract, OCC symbol, e.g. `NVDA261218C00150000`. |
| `opening` | query | boolean | Only orders larger than the open interest. Default `false`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Order id; ids rise with time within a session. |
| `time` | string | When it printed, UTC. |
| `contract` | string | OCC symbol, with the root it traded under (`SPXW` for SPX weeklies, `NDXP`, `RUTW`, `VIXW`). |
| `symbol` | string | Underlying (index options read `SPX`, `NDX`, `VIX`). |
| `type` | string | `call` or `put`. |
| `strike` | number | Strike. |
| `expiry` | string | Expiration, `YYYY-MM-DD`. |
| `dte` | integer | Calendar days to expiry from the session. |
| `otm_pct` | number | Percent out of the money (negative is in the money), rounded to the nearest 0.5%. |
| `size` | integer | Total aggregated contracts across the sweep or split. |
| `mid_price` | number | Contract midpoint price at execution; null when a two-sided market quote is unavailable. |
| `premium_usd` | integer | Aggregated [premium](https://tradytics.com/learn/options-premium-vs-contracts) at midpoint (`size * mid_price * 100`); null when `mid_price` is unavailable. |
| `side` | string | The [inferred trade side](https://tradytics.com/learn/how-to-tell-if-options-were-bought-or-sold): `bought` (`aggression` above 0), `sold` (below 0) or `mid`; null without a quote. |
| `aggression` | integer | Execution urgency score from `-3` (well below bid) through `0` (midpoint) to `3` (well above ask); null without a quote. |
| `side_checked` | boolean | `true` once `side` and `aggression` are verified against the market quote at the order's exact time, about a minute after execution; final from then on. |
| `kind` | string | `sweep` (multi-fill execution [across exchanges](https://tradytics.com/learn/sweep-vs-block-vs-split)) or `split` (multi-fill order split on one exchange). |
| `condition` | string | `spread`, `complex`, `floor`, `auction`, `iso` or null. |
| `opening` | boolean | [Size above the open interest](https://tradytics.com/learn/opening-or-closing-options-trade): likely new positions. Null without open interest. |
| `open_interest` | integer | Open interest before the session. Null for the reconstructed archive. |
| `iv` | number | Implied volatility. Null for VIX or when the contract cannot support a reliable estimate. |
| `iv_quality` | string | `low_vega` when a band of up to 20 volatility points moves the model price by less than a cent or the spread of a valid in-range quote, or when that quote also contains the zero-volatility price. The quote check can set this flag even if the solver returns null. |
| `delta` | number | Delta (puts negative). |
| `events` | array | `pre_earnings`, `post_earnings`, `ex_dividend`, `ssr`. |

Request: `GET https://tradytics.com/api/public/v1/options/flow?symbol=NVDA&from=2026-11-03&min_premium=500000&limit=3&apiKey=YOUR_API_KEY`

## One order

`GET /options/flow/{id}` (scope `options`)

One aggregated [options flow order](https://tradytics.com/learn/how-to-read-options-flow) (sweep or split) with the session's flow up to it, and how the contract performed after: its return on the next session and through expiry (or latest session until then). `outcome` is null until the session after the order has closed, or the contract has expired.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `id` | path | integer | An order's `id`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Order id; ids rise with time within a session. |
| `time` | string | When it printed, UTC. |
| `contract` | string | OCC symbol, with the root it traded under (`SPXW` for SPX weeklies, `NDXP`, `RUTW`, `VIXW`). |
| `symbol` | string | Underlying (index options read `SPX`, `NDX`, `VIX`). |
| `type` | string | `call` or `put`. |
| `strike` | number | Strike. |
| `expiry` | string | Expiration, `YYYY-MM-DD`. |
| `dte` | integer | Calendar days to expiry from the session. |
| `otm_pct` | number | Percent out of the money (negative is in the money), rounded to the nearest 0.5%. |
| `size` | integer | Total aggregated contracts across the sweep or split. |
| `mid_price` | number | Contract midpoint price at execution; null when a two-sided market quote is unavailable. |
| `premium_usd` | integer | Aggregated [premium](https://tradytics.com/learn/options-premium-vs-contracts) at midpoint (`size * mid_price * 100`); null when `mid_price` is unavailable. |
| `side` | string | The [inferred trade side](https://tradytics.com/learn/how-to-tell-if-options-were-bought-or-sold): `bought` (`aggression` above 0), `sold` (below 0) or `mid`; null without a quote. |
| `aggression` | integer | Execution urgency score from `-3` (well below bid) through `0` (midpoint) to `3` (well above ask); null without a quote. |
| `side_checked` | boolean | `true` once `side` and `aggression` are verified against the market quote at the order's exact time, about a minute after execution; final from then on. |
| `kind` | string | `sweep` (multi-fill execution [across exchanges](https://tradytics.com/learn/sweep-vs-block-vs-split)) or `split` (multi-fill order split on one exchange). |
| `condition` | string | `spread`, `complex`, `floor`, `auction`, `iso` or null. |
| `opening` | boolean | [Size above the open interest](https://tradytics.com/learn/opening-or-closing-options-trade): likely new positions. Null without open interest. |
| `open_interest` | integer | Open interest before the session. Null for the reconstructed archive. |
| `iv` | number | Implied volatility. Null for VIX or when the contract cannot support a reliable estimate. |
| `iv_quality` | string | `low_vega` when a band of up to 20 volatility points moves the model price by less than a cent or the spread of a valid in-range quote, or when that quote also contains the zero-volatility price. The quote check can set this flag even if the solver returns null. |
| `delta` | number | Delta (puts negative). |
| `events` | array | `pre_earnings`, `post_earnings`, `ex_dividend`, `ssr`. |
| `context` | object | The session up to and including the order: `session`, `contract_prints`, `contract_premium_usd`, `contract_net_premium_usd` (bought minus sold), `symbol_prints`, `symbol_premium_usd`, `symbol_net_premium_usd` (bullish minus bearish). |
| `outcome` | object | `next_date` and `next_return_pct` (null if the contract did not trade); `final_date`, `final_return_pct` (intrinsic value return at expiry once `expired`, using the open for AM-settled index monthlies and VIX, else the latest session) and `expired`; returns are measured against `mid_price`. |

Request: `GET https://tradytics.com/api/public/v1/options/flow/61364315?apiKey=YOUR_API_KEY`

## Flow timeline

`GET /options/flow/timeline` (scope `options`)

[Net call and put premium](https://tradytics.com/learn/what-is-net-options-flow), net delta and put/call per interval, oldest first. Without `symbol`: every single stock (no ETFs or index products). Intraday intervals cover one session (default the latest); `1d` takes `from`/`to` (default 30 days).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlyings, comma separated. Default all single stocks. |
| `interval` | query | string | `1m`, `5m`, `15m`, `1h` or `1d`. Default `5m`. |
| `date` | query | string | One session, `YYYY-MM-DD`, as it closed. |
| `from` | query | string | Start: `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | End: `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `dte` | query | integer | Only contracts expiring within this many days; `0` for [same-day](https://tradytics.com/learn/what-are-0dte-options). |

| Field | Type | Description |
| --- | --- | --- |
| `time` | string | Interval start, UTC (`1d`: the session's open). |
| `date` | string | Session. |
| `call_premium_usd` | integer | Bought minus sold, calls. |
| `put_premium_usd` | integer | Bought minus sold, puts. |
| `net_premium_usd` | integer | Call minus put: positive is bullish. |
| `net_delta_usd` | integer | Delta bought minus sold, in stock dollars. |
| `put_call_ratio` | number | [Put premium over call premium](https://tradytics.com/learn/what-is-the-put-call-ratio), all flow. |
| `prints` | integer | Flow count in the interval. |

Request: `GET https://tradytics.com/api/public/v1/options/flow/timeline?symbol=NVDA&interval=1d&from=2026-10-28&apiKey=YOUR_API_KEY`

## Flow leaders

`GET /options/flow/leaders` (scope `options`, cursor-paged)

Single stocks, or their sectors, ranked by [net premium](https://tradytics.com/learn/what-is-net-options-flow) for the latest session or `date`, with premium against their 20-session average.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `by` | query | string | `symbol` or `sector`. Default `symbol`. |
| `direction` | query | string | `bullish` or `bearish`. Bullish puts the most net bought first. Default `bullish`. |
| `date` | query | string | One session, `YYYY-MM-DD`, as it closed. |
| `limit` | query | integer | Rows per page, up to 100. Default `25`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Ticker (null by sector). |
| `sector` | string | Sector. |
| `net_premium_usd` | integer | Bullish minus bearish. |
| `bullish_premium_usd` | integer | Calls bought and puts sold. |
| `bearish_premium_usd` | integer | Puts bought and calls sold. |
| `premium_usd` | integer | All premium. |
| `prints` | integer | Flow count. |
| `premium_vs_average` | number | Premium over its 20-session daily average. |
| `change_pct` | number | The stock's change, % (a sector's: market-cap weighted). |

Request: `GET https://tradytics.com/api/public/v1/options/flow/leaders?direction=bullish&limit=5&apiKey=YOUR_API_KEY`

## Flow by strike

`GET /options/flow/strikes` (scope `options`, cursor-paged)

[Premium by strike](https://tradytics.com/learn/what-is-whales-positioning) and expiry for one underlying over the latest session, `date` or a range, busiest first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `SPY`. Required. |
| `date` | query | string | One session, `YYYY-MM-DD`, as it closed. |
| `from` | query | string | Start: `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | End: `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `expiry` | query | string | One expiry, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `strike` | number | Strike. |
| `expiry` | string | Expiration. |
| `call_premium_usd` | integer | Bought minus sold, calls. |
| `put_premium_usd` | integer | Bought minus sold, puts. |
| `net_premium_usd` | integer | Call minus put. |
| `premium_usd` | integer | All premium. |
| `prints` | integer | Flow count. |

Request: `GET https://tradytics.com/api/public/v1/options/flow/strikes?symbol=NVDA&from=2026-10-30&to=2026-11-05&limit=10&apiKey=YOUR_API_KEY`

## Unusual contracts

`GET /options/unusual` (scope `options`, cursor-paged)

Contracts whose [session volume ran past their open interest](https://tradytics.com/learn/volume-vs-open-interest), for the latest session or `date`. Largest premium first. Tagged spreads and complex legs are excluded by default. Use `include_spreads=true` to include them in gross premium.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlyings, comma separated, e.g. `NVDA,AMD`. Default all. |
| `date` | query | string | One session, `YYYY-MM-DD`, as it closed. |
| `type` | query | string | `call` or `put`. |
| `min_premium` | query | integer | Minimum premium in the contract's flow, USD. Default `100000`. |
| `sort` | query | string | `premium` or `volume_to_open_interest`. Default `premium`. |
| `include_spreads` | query | boolean | Include tagged spread and complex legs in gross premium and print counts. Net premium always excludes them. Default `false`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `contract` | string | OCC symbol, with the root it traded under (`SPXW` for SPX weeklies, `NDXP`, `RUTW`, `VIXW`). |
| `symbol` | string | Underlying (index options read `SPX`, `NDX`, `VIX`). |
| `type` | string | `call` or `put`. |
| `strike` | number | Strike. |
| `expiry` | string | Expiration, `YYYY-MM-DD`. |
| `dte` | integer | Calendar days to expiry from the session. |
| `open_interest` | integer | Open interest before the session. Null for the reconstructed archive. |
| `volume_to_open_interest` | number | Session volume relative to open interest. |
| `volume_to_average` | number | Session volume relative to its 20-session daily average. |
| `premium_usd` | integer | Total premium in its session flow. |
| `net_premium_usd` | integer | Bought minus sold. |
| `prints` | integer | Flow count in the session. |
| `otm_pct` | number | Percent out of the money (negative is in the money) at the latest activity, rounded to the nearest 0.5%. |
| `mid_price` | number | Contract midpoint price at the latest activity; null without a two-sided quote. |
| `iv` | number | Implied volatility at the latest activity. |
| `iv_quality` | string | `low_vega` when a band of up to 20 volatility points moves the model price by less than a cent or the spread of a valid in-range quote, or when that quote also contains the zero-volatility price. The quote check can set this flag even if the solver returns null. |
| `last_time` | string | Latest activity time, UTC. |

Request: `GET https://tradytics.com/api/public/v1/options/unusual?limit=10&apiKey=YOUR_API_KEY`
