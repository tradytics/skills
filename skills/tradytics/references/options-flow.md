# Options flow

Live and historical [options flow](https://tradytics.com/learn/what-is-options-flow): multi-fill sweeps and splits ($25K+) on every plan plus blocks and single-leg prints with live OPRA pricing on OPRA-signed Plus, Pro and Enterprise plans, cumulative [Market Net Flow](https://tradytics.com/learn/what-is-net-options-flow) and ticker Net Flow, plus summaries by time, symbol, strike and unusual contract.

## Options flow

`GET /options/flow` (scope `options`, cursor-paged)

Live and historical [options flow](https://tradytics.com/learn/tradytics-clean-options-flow) (sweeps, splits, blocks and single-leg prints on OPRA-signed Plus, Pro and Enterprise; smart-aggregated sweeps and splits on derived tiers), newest first. Defaults to the live session on paid plans and x402, or the previous completed session (delayed) on Free; pass `date` for a single session, `from`/`to` for a range, or `since` on paid plans to poll live orders oldest first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlyings, comma separated, e.g. `NVDA,AMD`. Default all. |
| `date` | query | string | One session, `YYYY-MM-DD`, as it closed. |
| `from` | query | string | Start: `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | End: `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `since` | query | integer | Only orders after this `id`, oldest first. |
| `type` | query | string | `call` or `put`. |
| `kind` | query | string | `sweep`, `split`, `block` or `single` (`block` and `single` require Plus, Pro or Enterprise with the OPRA agreement). |
| `side` | query | string | `bought`, `sold` or `mid`. |
| `min_premium` | query | integer | Minimum premium, USD. Default `0`. |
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
| `otm_pct` | number | Percent out of the money (negative is in the money; exact on Pro, Enterprise and indices, rounded to 0.5% on derived tiers). |
| `spot` | number | Underlying price at execution (Pro and Enterprise for stocks/ETFs; all plans for indices). |
| `size` | integer | Total contracts in the order (aggregated across fills for sweeps and splits). |
| `price` | number | Execution price per contract (Plus, Pro and Enterprise). |
| `bid` | number | OPRA bid price at execution (Plus, Pro and Enterprise). |
| `ask` | number | OPRA ask price at execution (Plus, Pro and Enterprise). |
| `mid_price` | number | Contract midpoint price at execution. |
| `premium_usd` | integer | Order [premium](https://tradytics.com/learn/options-premium-vs-contracts) in USD (execution notional on Plus, Pro and Enterprise; midpoint notional on derived tiers). |
| `side` | string | The [inferred trade side](https://tradytics.com/learn/how-to-tell-if-options-were-bought-or-sold): `bought` (`aggression` above 0), `sold` (below 0) or `mid`. |
| `aggression` | integer | Execution urgency score from `-3` (well below bid) through `0` (midpoint) to `3` (well above ask). |
| `side_checked` | boolean | `true` once `side` and `aggression` are verified against the market quote at the order's exact time. |
| `kind` | string | `sweep` (multi-fill execution [across exchanges](https://tradytics.com/learn/sweep-vs-block-vs-split)), `split` (multi-fill order split on one exchange), `block` (cross or 5,000+ contract print), or `single` (single-leg print). `block` and `single` are included on OPRA-signed Plus, Pro and Enterprise plans. |
| `condition` | string | `spread`, `complex`, `floor`, `auction`, `iso` or null. |
| `opening` | boolean | [Size above the open interest](https://tradytics.com/learn/opening-or-closing-options-trade): likely new positions. |
| `open_interest` | integer | Open interest before the session. |
| `volume` | integer | Contract session volume up to this print (Plus, Pro and Enterprise). |
| `iv` | number | Implied volatility. |
| `iv_quality` | string | Volatility solver quality flag (`low_vega` for low-vega deep ITM/OTM or near-expiry contracts). |
| `delta` | number | Delta (puts negative). |
| `events` | array | `pre_earnings`, `post_earnings`, `ex_dividend`, `ssr`. |

## One order

`GET /options/flow/{id}` (scope `options`)

One [options flow order](https://tradytics.com/learn/how-to-read-options-flow) (`sweep`, `split`, or `block`/`single` on OPRA-signed Plus, Pro and Enterprise) with intraday contract and symbol flow context plus post-trade next-session and through-expiry performance.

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
| `otm_pct` | number | Percent out of the money (negative is in the money; exact on Pro, Enterprise and indices, rounded to 0.5% on derived tiers). |
| `spot` | number | Underlying price at execution (Pro and Enterprise for stocks/ETFs; all plans for indices). |
| `size` | integer | Total contracts in the order (aggregated across fills for sweeps and splits). |
| `price` | number | Execution price per contract (Plus, Pro and Enterprise). |
| `bid` | number | OPRA bid price at execution (Plus, Pro and Enterprise). |
| `ask` | number | OPRA ask price at execution (Plus, Pro and Enterprise). |
| `mid_price` | number | Contract midpoint price at execution. |
| `premium_usd` | integer | Order [premium](https://tradytics.com/learn/options-premium-vs-contracts) in USD (execution notional on Plus, Pro and Enterprise; midpoint notional on derived tiers). |
| `side` | string | The [inferred trade side](https://tradytics.com/learn/how-to-tell-if-options-were-bought-or-sold): `bought` (`aggression` above 0), `sold` (below 0) or `mid`. |
| `aggression` | integer | Execution urgency score from `-3` (well below bid) through `0` (midpoint) to `3` (well above ask). |
| `side_checked` | boolean | `true` once `side` and `aggression` are verified against the market quote at the order's exact time. |
| `kind` | string | `sweep` (multi-fill execution [across exchanges](https://tradytics.com/learn/sweep-vs-block-vs-split)), `split` (multi-fill order split on one exchange), `block` (cross or 5,000+ contract print), or `single` (single-leg print). `block` and `single` are included on OPRA-signed Plus, Pro and Enterprise plans. |
| `condition` | string | `spread`, `complex`, `floor`, `auction`, `iso` or null. |
| `opening` | boolean | [Size above the open interest](https://tradytics.com/learn/opening-or-closing-options-trade): likely new positions. |
| `open_interest` | integer | Open interest before the session. |
| `volume` | integer | Contract session volume up to this print (Plus, Pro and Enterprise). |
| `iv` | number | Implied volatility. |
| `iv_quality` | string | Volatility solver quality flag (`low_vega` for low-vega deep ITM/OTM or near-expiry contracts). |
| `delta` | number | Delta (puts negative). |
| `events` | array | `pre_earnings`, `post_earnings`, `ex_dividend`, `ssr`. |
| `context` | object | The session up to and including the order: `session`, `contract_prints`, `contract_premium_usd`, `contract_net_premium_usd` (bought minus sold), `symbol_prints`, `symbol_premium_usd`, `symbol_net_premium_usd` (bullish minus bearish). |
| `outcome` | object | Post-trade performance: `next_date`, `next_return_pct`, `final_date`, `final_return_pct` and `expired` (plus `next_close` and `final_price` on Plus, Pro and Enterprise). |

## Net flow

`GET /options/flow/net` (scope `options`)

Cumulative [Net Flow](https://tradytics.com/learn/what-is-net-options-flow): calls bought minus sold against puts bought minus sold through the session or across 3 or 5 consecutive sessions. Omit `symbol` for [Market Net Flow](https://tradytics.com/learn/history-of-market-net-flow) across US stocks, or pass an index ETF (`SPY`, `QQQ`, `IWM`), `SPX`, or any stock symbol. Single-stock and market series weight each order by expiry decay and filter out spreads and deep in-the-money prints.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying (e.g. `NVDA`, `SPY`, `SPX`). Omit for Market Net Flow. |
| `days` | query | integer | Consecutive trading sessions to accumulate: `1`, `3` or `5`. Default `1`. |
| `date` | query | string | End session, `YYYY-MM-DD`. Default the latest session. |
| `dte` | query | integer | Only contracts expiring within this many days; `0` for [same-day](https://tradytics.com/learn/what-are-0dte-options). |
| `interval` | query | string | Point cadence: `1m`, `5m` or `15m`. Default `1m`. |

| Field | Type | Description |
| --- | --- | --- |
| `scope` | string | `market` (all US stocks), `index` (`SPY`, `QQQ`, `IWM`) or `symbol`. |
| `symbol` | string | Underlying symbol, or null for `scope=market`. |
| `date` | string | End session, `YYYY-MM-DD`. |
| `days` | integer | Sessions accumulated (`1`, `3` or `5`). |
| `dte` | integer | Maximum DTE filter applied, or null for all expiries. |
| `interval` | string | Point cadence (`1m`, `5m` or `15m`). |
| `call_premium_usd` | integer | Cumulative net call premium (bought minus sold) at the end of the window. |
| `put_premium_usd` | integer | Cumulative net put premium (bought minus sold) at the end of the window. |
| `net_premium_usd` | integer | Call minus put net premium (positive is bullish). |
| `points[]` | array | Chronological cumulative series: `time` (UTC), `date`, `call_premium_usd`, `put_premium_usd` and `net_premium_usd`. |

## Flow timeline

`GET /options/flow/timeline` (scope `options`)

[Net call and put premium](https://tradytics.com/learn/what-is-net-options-flow), net delta and put/call ratio per interval, oldest first. Without `symbol`, aggregates across single stocks. Intraday intervals cover one session (default the latest); `1d` takes `from`/`to` (default 30 days).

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
| `price` | number | Underlying or SPY close in the interval (Pro and Enterprise, plus index symbols on all plans). |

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
| `price` | number | Latest or session close price for symbol leaders (Pro and Enterprise). |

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

## Unusual contracts

`GET /options/unusual` (scope `options`, cursor-paged)

Contracts whose [session volume ran past open interest](https://tradytics.com/learn/volume-vs-open-interest) for the latest session or `date`, ranked by premium. Focuses on directional single-leg activity by default; pass `include_spreads=true` to include multi-leg spreads in gross premium.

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
| `open_interest` | integer | Open interest before the session. |
| `volume` | integer | Contract session volume (Plus, Pro and Enterprise). |
| `average_volume` | number | 20-session daily average contract volume (Plus, Pro and Enterprise). |
| `volume_to_open_interest` | number | Session volume relative to open interest. |
| `volume_to_average` | number | Session volume relative to its 20-session daily average. |
| `premium_usd` | integer | Total premium in its session flow. |
| `net_premium_usd` | integer | Bought minus sold. |
| `prints` | integer | Flow count in the session. |
| `otm_pct` | number | Percent out of the money (negative is in the money) at the latest activity. |
| `spot` | number | Underlying price at the latest activity (Pro and Enterprise for stocks/ETFs; all plans for indices). |
| `price` | number | Last OPRA print price (Plus, Pro and Enterprise). |
| `bid` | number | OPRA bid price at the latest activity (Plus, Pro and Enterprise). |
| `ask` | number | OPRA ask price at the latest activity (Plus, Pro and Enterprise). |
| `mid_price` | number | Contract midpoint price at the latest activity. |
| `iv` | number | Implied volatility at the latest activity. |
| `iv_quality` | string | Volatility solver quality flag (`low_vega` for low-vega deep ITM/OTM or near-expiry contracts). |
| `last_time` | string | Latest activity time, UTC. |
