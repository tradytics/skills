# Dark pool

Live and historical [dark pool block flow](https://tradytics.com/learn/block-trades-vs-dark-pool-prints) aggregated in intraday intervals with buy-side and sell-side pressure and per-venue totals, alongside institutional [price levels](https://tradytics.com/learn/what-are-dark-pool-levels), SPY and QQQ reversals, and 12-month ranked daily summaries.

## Dark pool flow

`GET /darkpool/flow` (scope `darkpool`)

Live and historical [institutional dark pool flow](https://tradytics.com/learn/what-are-dark-pool-prints) aggregated into 5m, 15m, 30m or 1h buckets, oldest first. Defaults to the live session on paid plans and x402, or the previous completed session (delayed) on Free. Tracks off-exchange and lit-exchange block notional, inferred buy vs sell pressure, and per-venue dollar totals.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Tickers, comma separated (e.g. `AAPL,NVDA`). Omit for market-wide block flow. |
| `interval` | query | string | Time bucket size: `5m`, `15m`, `30m`, or `1h`. Default `5m`. |
| `date` | query | string | One session, `YYYY-MM-DD`. |
| `from` | query | string | Start: `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | End: `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `min_notional` | query | integer | Minimum block notional per print included in the aggregation, USD. Default `0`. |
| `venue` | query | string | `all`, `dark_pool`, or `exchange`. Default `all`. |

| Field | Type | Description |
| --- | --- | --- |
| `time` | string | Bucket start time, UTC. |
| `date` | string | Trading session. |
| `dark_notional_usd` | integer | Off-exchange dark pool block notional, USD. |
| `exchange_notional_usd` | integer | Lit-exchange block notional, USD. |
| `total_notional_usd` | integer | Combined off-exchange and lit-exchange block notional, USD. |
| `dark_share` | number | Fraction of block notional printed off-exchange (`0` to `1`). |
| `prints` | integer | Total block prints in the bucket. |
| `dark_prints` | integer | Off-exchange dark pool block prints in the bucket. |
| `exchange_prints` | integer | Lit-exchange block prints in the bucket. |
| `buy_notional_usd` | integer | Notional filled at or above the ask, USD. |
| `sell_notional_usd` | integer | Notional filled at or below the bid, USD. |
| `mid_notional_usd` | integer | Notional filled near the midpoint, USD. |
| `net_notional_usd` | integer | Inferred net directional flow (`buy_notional_usd - sell_notional_usd`), USD. |
| `venues` | object | Block notional USD broken down by venue (e.g. `dark_pool`, `nyse_texas`, `nasdaq`, `nyse_arca`). |

## Dark pool levels

`GET /darkpool/levels` (scope `darkpool`)

The [price levels](https://tradytics.com/learn/what-are-dark-pool-levels) with the most dark pool block money over the last `window` sessions to `date`, biggest first: off-exchange block trades in bins of 0.25% of the last close.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Ticker, e.g. `AAPL`. Required. |
| `date` | query | string | One session, `YYYY-MM-DD`. |
| `window` | query | integer | Sessions, up to 250. Default `10`. |
| `limit` | query | integer | Levels, up to 200. Default `20`. |

| Field | Type | Description |
| --- | --- | --- |
| `price` | number | Notional-weighted price of the level. |
| `low` | number | Lower price bound of the bin. |
| `high` | number | Upper price bound of the bin. |
| `notional_usd` | integer | Total dark pool notional in the bin, USD. |
| `prints` | integer | Number of dark pool prints in the bin. |
| `share` | number | Fraction of the window's total dark pool notional. |
| `distance_pct` | number | Signed percent distance from the last close. |

## Dark pool reversals

`GET /darkpool/reversals` (scope `darkpool`)

Active dark pool reversal bands for `SPY` and `QQQ`, ready to plot in your own charting software or scripts, with live reversal status during the session. Supported for `SPY` and `QQQ` only. See the [SPY and QQQ dark pool reversals study](https://tradytics.com/studies/spy-qqq-dark-pool-reversals).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Ticker symbol. Supported for `SPY` and `QQQ` only. Required. |
| `date` | query | string | Optional session date (`YYYY-MM-DD`) to retrieve the historical bands active on that session. Omit for the current session. |

| Field | Type | Description |
| --- | --- | --- |
| `price` | number | Center price of the dark pool reversal zone. |
| `band_low` | number | Lower price bound of the reversal zone. |
| `band_high` | number | Upper price bound of the reversal zone. |
| `notional_usd` | integer | Institutional dark pool dollar volume behind this zone, USD. |
| `source_date` | string | Prior trading session (`YYYY-MM-DD`) that established this zone. |
| `distance_pct` | number | Signed percent distance from current spot to `price` (positive above spot, negative below; `null` on historical `date`). |
| `role` | string | Band position relative to current spot: `support`, `resistance`, or `in_zone` (`null` on historical `date`). |
| `trap_direction` | string | Active live reversal direction: `down` (bounce setup), `up` (fade setup), or `null`. |
| `trap_at` | string | UTC timestamp when the latest intraday reversal triggered, or `null`. |
| `safe_to_fade` | boolean | Whether current intraday market conditions are favorable for fading a triggered reversal (`null` on historical `date`). |
| `meta.source_date` | string | Prior trading session (`YYYY-MM-DD`) that established the active zones. |

## Dark pool by day

`GET /darkpool/daily` (scope `darkpool`, cursor-paged)

[Session totals](https://tradytics.com/learn/ranked-dark-pool-prints), newest first: one stock's daily dark pool history, or a session's top symbols ranked by off-exchange notional and rolling 12-month rank.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | One ticker. Omit for a session's top names. |
| `date` | query | string | One session, `YYYY-MM-DD`. |
| `from` | query | string | Start: `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | End: `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `date` | string | Trading session date (`YYYY-MM-DD`). |
| `symbol` | string | Stock ticker symbol. |
| `dark_notional_usd` | integer | Off-exchange block notional in USD. |
| `exchange_notional_usd` | integer | Lit-exchange block notional in USD. |
| `closing_auction_usd` | integer | Closing auction dollar volume in USD. |
| `opening_auction_usd` | integer | Opening auction dollar volume in USD. |
| `prints` | integer | Number of block trades. |
| `close` | number | Session close (or latest intraday level). |
| `rank` | integer | The session's rank by `dark_notional_usd` over the rolling 12 months ending on that session. |
