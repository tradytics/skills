# News

Proprietary market news: why major and moving stocks are moving, plus market digests updated throughout the session and verified against Tradytics data.

## News

`GET /news` (scope `market`, cursor-paged)

Proprietary company stories and market digests, newest first. Major US equities, top movers and earnings reporters receive stories updated through the session, alongside market digests published every 30 minutes.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Comma-separated tickers: their stories and the market digests that cover them. |
| `type` | query | string | `market` or `company`. |
| `from` | query | string | Earliest, `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | Latest, `YYYY-MM-DD` or an RFC 3339 time. |
| `limit` | query | integer | Rows per page, up to 500. Default `50`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Item id. |
| `time` | string | Published, UTC. |
| `type` | string | `market` (a digest) or `company` (a story). |
| `symbols` | array | Tickers it covers; a company story's own ticker first. |
| `title, summary` | string | Headline and concise summary. |
| `body` | string | The full story in Markdown. Market digests include titled sections and upcoming catalysts. |
| `change_pct` | number | Session percentage change when published (S&P 500 for market digests). |

Request: `GET https://tradytics.com/api/public/v1/news?symbol=NVDA&limit=10&apiKey=YOUR_API_KEY`
