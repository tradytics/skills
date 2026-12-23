# Insights

What the market did and why, and why each stock is moving.

## Market digest

`GET /insights/market` (scope `market`)

Live [market digest](https://tradytics.com/learn/stock-market-data-api) with a headline, summary, three top stories and upcoming macro events, refreshed every 30 minutes during the session.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `date` | query | string | The last digest of a past session, `YYYY-MM-DD`. |

| Field | Type | Description |
| --- | --- | --- |
| `title` | string | Market digest headline. |
| `summary` | string | Concise market summary. |
| `time` | string | When it was written, UTC. |
| `sections[]` | array | `title`, `summary` and `symbols` per story. |
| `events` | array | Upcoming events, one line each. |

## Why it's moving

`GET /insights/movers` (scope `market`, cursor-paged)

Latest [catalyst summary behind each stock's move](https://tradytics.com/learn/tradytics-research-pages), newest first, updated throughout the session across the largest and most active US stocks.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Comma-separated tickers. |
| `limit` | query | integer | Rows per page, up to 500. Default `50`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Stock ticker symbol. |
| `name` | string | Company short name. |
| `title` | string | One-line catalyst headline. |
| `summary` | string | Concise paragraph explaining the stock move. |
| `time` | string | Written, UTC. |
