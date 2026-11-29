# Dark pool

[Block prints](https://tradytics.com/learn/block-trades-vs-dark-pool-prints) of 25,000+ shares and $250K+ on and off exchange, live and since 2022-01-03, with ranks based on each symbol’s rolling 12 months, with [price levels](https://tradytics.com/learn/what-are-dark-pool-levels) and daily totals.

## Dark pool prints

`GET /darkpool/prints` (scope `darkpool`, cursor-paged)

[Off-exchange block prints](https://tradytics.com/learn/what-are-dark-pool-prints), newest or largest first. Use `venue=exchange` for exchange blocks or `venue=all` for both. Opening and closing auction requests default to exchange venues. Gross price outliers are excluded using quote or unadjusted session prices. Ranks appear after a session is ranked. Pass `since` to poll the live session as prints arrive.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Tickers, comma separated. Default all. |
| `date` | query | string | One session, `YYYY-MM-DD`. |
| `from` | query | string | Start: `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | End: `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `since` | query | integer | Only prints that arrived after the one with this `id`, as they arrived. |
| `min_notional` | query | integer | Minimum notional, USD. Default `0`. |
| `kind` | query | string | `trade`, `close` or `open` (the auctions). |
| `venue` | query | string | `dark_pool`, `exchange` or `all`. Defaults to dark_pool, or exchange for `kind=open` and `kind=close`. |
| `max_rank` | query | integer | Only prints ranked this high or better. |
| `sort` | query | string | `time` or `notional`. Default `time`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Print id, the same live and archived: the session, the ticker and the tape's sequence number. Unique; pages run by time, then id. |
| `time` | string | When it printed, UTC. |
| `symbol` | string | Ticker. |
| `price` | number | Price. |
| `size` | integer | Shares. |
| `notional_usd` | integer | Price times shares. |
| `venue` | string | `dark_pool` or the exchange: `nyse`, `nasdaq`, `nyse_arca`, `cboe_bzx` … |
| `conditions` | array | [Sale conditions](https://tradytics.com/learn/how-to-read-dark-pool-prints): `form_t`, `average_price`, `prior_reference_price`, `contingent`, `qualified_contingent`, `derivatively_priced`, `cross`, `closing`, `intermarket_sweep`, `seller`, `sold_out_of_sequence`, `stock_option`. |
| `kind` | string | `trade`, `close` or `open`. |
| `rank` | integer | [Its place by notional](https://tradytics.com/learn/ranked-dark-pool-prints) among the stock's prints of its kind in the rolling 12 months ending on that session (1 is largest). Null before ranking. |
| `bid` | number | Saved bid at the print, or null if unavailable. |
| `ask` | number | Saved ask at the print, or null if unavailable. |
| `filled` | string | Print price relative to the saved bid and ask. `below_bid`, `near_bid`, `mid`, `near_ask`, `above_ask`, or null if no usable quote was saved. |
| `meta.rank_status` | string | For the returned page. `ready` if all prints have a rank, `partial` if some do, `unavailable` if none do, or `empty` if no prints match. |

Request: `GET https://tradytics.com/api/public/v1/darkpool/prints?symbol=AAPL&from=2026-10-28&to=2026-11-04&limit=3&apiKey=YOUR_API_KEY`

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
| `price` | number | Notional-weighted price. |
| `low, high` | number | The bin's bounds. |
| `notional_usd` | integer | Dark pool notional. |
| `prints` | integer | Prints. |
| `share` | number | Of the window's dark pool notional. |
| `distance_pct` | number | From the last close, %. |

Request: `GET https://tradytics.com/api/public/v1/darkpool/levels?symbol=AAPL&window=10&apiKey=YOUR_API_KEY`

## Dark pool by day

`GET /darkpool/daily` (scope `darkpool`, cursor-paged)

[Session totals](https://tradytics.com/learn/ranked-dark-pool-prints) newest first: one stock's sessions (default the last year, zeros on a session it traded without blocks), or without `symbol` one session's names by dark pool notional. Daily ranks use the rolling 12 months ending on each session.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | One ticker. Leave out for a session's top names. |
| `date` | query | string | One session, `YYYY-MM-DD`. |
| `from` | query | string | Start: `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | End: `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `date` | string | Session. |
| `symbol` | string | Ticker. |
| `dark_notional_usd` | integer | Off-exchange block trades. |
| `exchange_notional_usd` | integer | Block trades on exchanges. |
| `closing_auction_usd, opening_auction_usd` | integer | The auctions; null for the live session. |
| `prints` | integer | Block trades. |
| `close` | number | Close (last for the live session). |
| `rank` | integer | The session's place by `dark_notional_usd` among the stock's sessions over the 12 months to it; null without dark pool trades. |

Request: `GET https://tradytics.com/api/public/v1/darkpool/daily?symbol=AAPL&from=2026-10-01&apiKey=YOUR_API_KEY`
