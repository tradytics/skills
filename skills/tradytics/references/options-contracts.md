# Options contracts

Live OPRA option chains, single-contract snapshots and historical OHLCV contract bars (OPRA-signed Plus, Pro and Enterprise), listed expirations, the market-wide contract screener with [greeks](https://tradytics.com/learn/options-greeks-explained), IV and OPRA pricing (Plus, Pro and Enterprise), and [open interest](https://tradytics.com/learn/what-is-open-interest) by strike or expiry.

## Option chain

`GET /options/chain` (scope `options`, cursor-paged)

A symbol's standard option contracts (100 shares) with live OPRA bid/ask quotes, volume, [open interest](https://tradytics.com/learn/what-is-open-interest), IV and Greeks, live or any historical closing session via `date` (OPRA-signed Plus, Pro and Enterprise). Sorted by expiry, strike, calls first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `AAPL`. Required. |
| `expiry` | query | string | One expiry, `YYYY-MM-DD`. |
| `type` | query | string | `call` or `put`. |
| `min_dte` | query | integer | Fewest days to expiry. |
| `max_dte` | query | integer | Most days to expiry. |
| `min_strike` | query | number | Lowest strike. |
| `max_strike` | query | number | Highest strike. |
| `min_otm_pct` | query | number | Least [out of the money](https://tradytics.com/learn/itm-atm-otm), % (negative is in the money). |
| `max_otm_pct` | query | number | Most out of the money, %. |
| `min_delta` | query | number | Lowest absolute delta, 0 to 1. |
| `max_delta` | query | number | Highest absolute delta, 0 to 1. |
| `date` | query | string | A past session, `YYYY-MM-DD`: as it stood at the close. Default the latest. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `contract` | string | OCC symbol. |
| `type` | string | `call` or `put`. |
| `strike` | number | Strike. |
| `expiry` | string | Expiration, `YYYY-MM-DD`. |
| `dte` | integer | Calendar days to expiry. |
| `bid` | number | OPRA bid price per contract; null without a bid. |
| `ask` | number | OPRA ask price per contract; null without an offer. |
| `mid` | number | Midpoint of OPRA bid and ask; null without a two-sided quote. |
| `last` | number | Last OPRA trade price. |
| `volume` | integer | Contracts traded in the session. |
| `open_interest` | integer | Open contracts as of the session before. |
| `iv` | number | [Implied volatility](https://tradytics.com/learn/what-is-implied-volatility). Black-Scholes with carry estimated from put-call parity on stored chains; zero carry on live quotes. |
| `delta` | number | [Option delta](https://tradytics.com/learn/options-greeks-explained) (calls positive, puts negative). |
| `gamma` | number | Option gamma (delta sensitivity per $1 underlying move). |
| `theta` | number | Option theta (time decay per calendar day). |
| `vega` | number | Option vega (price sensitivity per 1 percentage point of IV). |
| `underlying_price` | number | Underlying price matched to the quote time, or the stored session close for `date`. |
| `underlying_price_at` | string | UTC time of the underlying price, when available for a live quote. |
| `updated_at` | string | Time of the quote, UTC. |

## Expirations

`GET /options/expirations` (scope `options`)

Every listed expiry, soonest first, with its contracts, strikes and [cycle](https://tradytics.com/learn/what-is-opex).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `AAPL`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `expiry` | string | Expiration, `YYYY-MM-DD`. |
| `dte` | integer | Calendar days to expiry. |
| `contracts` | integer | Calls and puts listed. |
| `strikes` | integer | Distinct strikes. |
| `cycle` | string | `monthly` (the third Friday), `quarterly` (a quarter's last weekday) or `weekly`. |

## Contracts

`GET /options/contracts` (scope `options`, cursor-paged)

Option contracts across US stocks, ETFs and indices at the latest close (or `date`'s): the [options screener](https://tradytics.com/learn/options-market-data-api). Free, Business and Scale receive derived Greeks, IV, open interest and vol/OI ratio; Plus, Pro and Enterprise add OPRA bid/ask, last, VWAP, volume, premium and price/volume filters; Pro and Enterprise also include `underlying_price`.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Comma-separated underlyings, up to 100. Default the whole market. |
| `sort` | query | string | `open_interest`, `open_interest_change`, `iv`, `iv_change`, `volume_to_open_interest`, plus `volume` and `premium` (Plus, Pro and Enterprise). Default `open_interest`. |
| `order` | query | string | `desc` or `asc`. Default `desc`. |
| `type` | query | string | `call` or `put`. |
| `expiry` | query | string | One expiry, `YYYY-MM-DD`. |
| `min_dte` | query | integer | Fewest days to expiry. |
| `max_dte` | query | integer | Most days to expiry. |
| `min_strike` | query | number | Lowest strike. |
| `max_strike` | query | number | Highest strike. |
| `min_otm_pct` | query | number | Least [out of the money](https://tradytics.com/learn/itm-atm-otm), % (negative is in the money). |
| `max_otm_pct` | query | number | Most out of the money, %. |
| `min_delta` | query | number | Lowest absolute delta, 0 to 1. |
| `max_delta` | query | number | Highest absolute delta, 0 to 1. |
| `min_open_interest` | query | integer | Least open interest. |
| `min_volume` | query | integer | Fewest contracts traded (Plus, Pro and Enterprise). |
| `min_price` | query | number | Lowest option mid price (Plus, Pro and Enterprise). |
| `max_price` | query | number | Highest option mid price (Plus, Pro and Enterprise). |
| `date` | query | string | A past session, `YYYY-MM-DD`: as it stood at the close. Default the latest. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `contract` | string | OCC symbol. |
| `symbol` | string | Underlying. |
| `type` | string | `call` or `put`. |
| `strike` | number | Strike. |
| `expiry` | string | Expiration, `YYYY-MM-DD`. |
| `dte` | integer | Calendar days to expiry. |
| `underlying_price` | number | Underlying close (Pro and Enterprise, plus index underlyings on all plans). |
| `otm_pct` | number | Out of the money, % (exact on Pro, Enterprise and indices; rounded to nearest 0.5% on derived tiers). |
| `bid` | number | OPRA bid price (Plus, Pro and Enterprise). |
| `ask` | number | OPRA ask price (Plus, Pro and Enterprise). |
| `mid` | number | OPRA midpoint price (Plus, Pro and Enterprise). |
| `last` | number | Last OPRA trade price (Plus, Pro and Enterprise). |
| `vwap` | number | Session volume-weighted average contract price (Plus, Pro and Enterprise). |
| `volume` | integer | Contracts traded in the session (Plus, Pro and Enterprise). |
| `premium_usd` | integer | Session notional traded, USD (Plus, Pro and Enterprise). |
| `open_interest` | integer | Open contracts as of the session before. |
| `open_interest_change` | integer | Change since the session before. |
| `volume_to_open_interest` | number | [Volume over open interest](https://tradytics.com/learn/volume-vs-open-interest). |
| `iv_change` | number | IV change since the session before. |
| `iv` | number | [Implied volatility](https://tradytics.com/learn/what-is-implied-volatility). Black-Scholes with carry estimated from put-call parity on stored chains; zero carry on live quotes. |
| `delta` | number | [Option delta](https://tradytics.com/learn/options-greeks-explained) (calls positive, puts negative). |
| `gamma` | number | Option gamma (delta sensitivity per $1 underlying move). |
| `theta` | number | Option theta (time decay per calendar day). |
| `vega` | number | Option vega (price sensitivity per 1 percentage point of IV). |

## Contract

`GET /options/contracts/{contract}` (scope `options`)

One option contract snapshot with live OPRA bid/ask quote, last trade, session OHLCV, open interest, IV and [Greeks](https://tradytics.com/learn/options-greeks-explained) (OPRA-signed Plus, Pro and Enterprise). Falls back to the saved closing quote outside regular hours.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `contract` | path | string | OCC symbol, e.g. `SPY271217C00750000` (`O:` prefix optional). Required. |

| Field | Type | Description |
| --- | --- | --- |
| `contract` | string | OCC symbol. |
| `symbol` | string | Underlying. |
| `type` | string | `call` or `put`. |
| `strike` | number | Strike. |
| `expiry` | string | Expiration, `YYYY-MM-DD`. |
| `dte` | integer | Calendar days to expiry. |
| `shares_per_contract` | integer | Shares delivered. |
| `adjusted` | boolean | True for a non-standard deliverable after a split, spin-off or special dividend (no IV, Greeks or break-even). |
| `bid` | number | OPRA bid price per contract; null without a bid. |
| `ask` | number | OPRA ask price per contract; null without an offer. |
| `mid` | number | Midpoint of OPRA bid and ask; null without a two-sided quote. |
| `last` | number | Last OPRA trade price. |
| `bid_size` | integer | Contracts quoted at the bid. |
| `ask_size` | integer | Contracts quoted at the ask. |
| `last_size` | integer | Contracts in the last trade. |
| `last_trade_at` | string | Time of the last trade, UTC. |
| `open` | number | Session opening contract price. |
| `high` | number | Session high contract price. |
| `low` | number | Session low contract price. |
| `close` | number | Session latest or closing contract price. |
| `previous_close` | number | The session before's close. |
| `change_pct` | number | Change from `previous_close`, %. |
| `volume` | integer | Contracts traded in the session. |
| `open_interest` | integer | Open contracts as of the session before. |
| `quote_source` | string | `vendor` for the live quote or `closing_snapshot` for the saved closing quote. Null if unavailable. |
| `underlying_price` | number | Underlying price matched to the live quote, or the official close for a saved closing snapshot. |
| `underlying_price_at` | string | UTC time of the underlying price. |
| `iv` | number | Black-Scholes implied volatility on the mid at quote time. |
| `delta` | number | Option delta at quote time. |
| `gamma` | number | Option gamma at quote time. |
| `theta` | number | Option theta per calendar day at quote time. |
| `vega` | number | Option vega per volatility point at quote time. |
| `break_even_price` | number | Strike plus (call) or minus (put) the mid. |
| `updated_at` | string | Time of the quote, UTC. |

## Contract bars

`GET /options/contracts/{contract}/bars` (scope `options`, cursor-paged)

[OHLCV bars](https://tradytics.com/learn/options-market-data-api) with VWAP for one option contract, oldest first (OPRA-signed Plus, Pro and Enterprise). Without `from`: 5 days of `1m`, 10 of `5m`, 20 of `15m`, 60 of `1h`, or a year of `1d`.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `contract` | path | string | OCC symbol, e.g. `SPY271217C00750000` (`O:` prefix optional). Required. |
| `timeframe` | query | string | `1m`, `5m`, `15m`, `1h` or `1d`. Default `1d`. |
| `from` | query | string | Earliest bar, `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | Latest bar, `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `limit` | query | integer | Rows per page, up to 5000. Default `500`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `time` | string | Bar start, UTC; daily bars carry the session date at 00:00 UTC. |
| `open` | number | Opening contract price. |
| `high` | number | High contract price. |
| `low` | number | Low contract price. |
| `close` | number | Closing contract price. |
| `volume` | integer | Contracts traded in the bar. |
| `vwap` | number | Volume-weighted average price. |
| `trades` | integer | Trades in the bar. |

## Open interest

`GET /options/open-interest` (scope `options`, cursor-paged)

Call and put [open interest](https://tradytics.com/learn/what-is-open-interest) by strike or by expiry with the change since the session before, at the latest close (or `date`'s).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `AAPL`. Required. |
| `by` | query | string | `strike` or `expiry`. Default `strike`. |
| `expiry` | query | string | One expiry, `YYYY-MM-DD`. Default all. |
| `date` | query | string | A past session, `YYYY-MM-DD`: as it stood at the close. Default the latest. |
| `limit` | query | integer | Rows per page, up to 1000. Default `1000`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `strike` | number | Strike; null by expiry. |
| `expiry` | string | `YYYY-MM-DD`; null by strike across all expiries. |
| `call_open_interest` | integer | Open call contracts. |
| `put_open_interest` | integer | Open put contracts. |
| `call_open_interest_change` | integer | Change in call open interest since the prior session. |
| `put_open_interest_change` | integer | Change in put open interest since the prior session. |
