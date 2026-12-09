# Dealer positioning

[Dealer gamma](https://tradytics.com/learn/what-is-gamma-exposure-gex), delta, vanna and charm by strike or expiry for about 2,500 stocks, ETFs and indices. SPX same-day gamma updates every 30 seconds during regular market hours. The [wider model](https://tradytics.com/learn/how-tradytics-models-dealer-positioning) runs every five minutes.

## Dealer exposure

`GET /options/exposure` (scope `options`)

[Gamma exposure](https://tradytics.com/learn/what-is-gamma-exposure-gex) estimates how much dealer hedging changes per 1% move. Use `symbol=SPX&greek=gamma&dte=0` for SPX [0DTE GEX](https://tradytics.com/learn/what-is-0dte-gex), updated every 30 seconds during regular market hours. Use `date` for a session’s latest run or `at` for a specific instant. The spot and levels come from that run. Pass `limit` to page through `data.rows` and follow `data.next_cursor`.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `SPY`. Required. |
| `greek` | query | string | `gamma`, `delta`, `vanna` or `charm`. See [vanna and charm exposure](https://tradytics.com/learn/what-are-vanna-and-charm-exposure). Default `gamma`. |
| `by` | query | string | `strike` or `expiry`. Default `strike`. |
| `expiry` | query | string | One expiry, `YYYY-MM-DD`. |
| `dte` | query | integer | Only expiries within this many days. `0` for same-day. |
| `at` | query | string | A moment, RFC 3339. Returns the latest run at or before it. |
| `date` | query | string | One session, YYYY-MM-DD. Returns the latest run for that session. |
| `limit` | query | integer | Rows to return, up to 1000. Omit to return all rows. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Underlying. |
| `time` | string | When the run was written, UTC. |
| `date` | string | The model's session. |
| `spot` | number | The underlying price used by the returned model run. |
| `spot_at` | string | UTC timestamp of the price used. Present on 30-second SPX same-day gamma snapshots. |
| `greek` | string | As asked. |
| `unit` | string | `usd_per_1pct_move` (gamma), `shares` (delta), `usd_per_vol_point` (vanna), `shares_per_day` (charm). |
| `model` | string | [Who the dealers are short and long](https://tradytics.com/learn/how-tradytics-models-dealer-positioning). |
| `total` | number | Net across the full result, before pagination. |
| `levels` | object | `call_wall` and `put_wall` (the [call and put walls](https://tradytics.com/learn/call-wall-and-put-wall): spot-sided open-interest gamma peaks at or above and at or below spot), `major_positive` and `major_negative` (the strikes with the largest positive and most negative net dealer gamma in the view, else null), `flip` (the [gamma flip](https://tradytics.com/learn/what-is-the-gamma-flip) within 5% of spot, else null), `max_pain` ([max pain](https://tradytics.com/learn/what-is-max-pain): the strike where the expiry's open contracts pay holders least: the expiry asked, else the nearest). |
| `rows[]` | array | Rows ordered by strike or expiry. Each row contains call, put and net exposure. |
| `next_cursor` | string | Cursor for the next page of rows, pinned to this run. Present when paging. Null on the last page. |
| `next_url` | string | URL for the next page, without an API key. Present when paging. |

Request: `GET https://tradytics.com/api/public/v1/options/exposure?symbol=SPY&greek=gamma&dte=7&apiKey=YOUR_API_KEY`

## Exposure history

`GET /options/exposure/history` (scope `options`, cursor-paged)

Daily dealer net delta and [net gamma](https://tradytics.com/learn/what-is-gamma-exposure-gex) against the close, each session of about 18 months, oldest first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `SPY`. Required. |
| `from` | query | string | Start: `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | End: `YYYY-MM-DD` or an RFC 3339 time. Default now. |
| `limit` | query | integer | Rows to return, up to 1000. Omit to return all rows. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `date` | string | Session. |
| `close` | number | Close. |
| `net_delta` | integer | Dealer delta, shares, every expiry. |
| `net_gamma_usd` | integer | Dealer gamma, dollars of delta per 1% move. |

Request: `GET https://tradytics.com/api/public/v1/options/exposure/history?symbol=SPY&from=2026-10-01&apiKey=YOUR_API_KEY`
