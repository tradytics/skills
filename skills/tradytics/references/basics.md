# Rate limits

Every plan includes access to all derived market datasets. Personal plans include 5/min and 50/day on Free, 10/min and 1,000/day on Plus, and 300/min and 50,000/day on Pro. Commercial plans include 1,000/min and 250,000/day on Business, and 3,000/min and 1,000,000/day on Scale. All keys and MCP connections share one account allowance.

The minute limit counts every call. The daily quota counts answered calls only: errors are handed back. The day resets at 00:00 UTC.

See [Pricing and limits](https://tradytics.com/docs/pricing) for plan comparisons, [Datasets and coverage](https://tradytics.com/docs/coverage) for freshness and history depth, or [Enterprise](https://tradytics.com/enterprise) for commercial redistribution.

## Headers

Every response says where you stand:

| Header | Meaning |
| --- | --- |
| `X-RateLimit-Limit` | Calls allowed per minute |
| `X-RateLimit-Remaining` | Calls left this minute |
| `X-RateLimit-Reset` | Seconds until the minute resets |
| `X-RateLimit-Limit-Day` | Calls allowed per day |
| `X-RateLimit-Remaining-Day` | Calls left today |
| `X-RateLimit-Reset-Day` | Seconds until 00:00 UTC |
| `X-Request-Id` | This call's id, for support |
| `X-Response-Time` | Time spent on our side |

## Going over

Past either limit the API answers `429` with `rate_limited` (the minute) or `quota_exceeded` (the day), and a `Retry-After` header in seconds. Wait that long and retry.

```text
HTTP/1.1 429 Too Many Requests
Retry-After: 41
X-RateLimit-Remaining: 0

{"error": {"status": 429, "code": "rate_limited", "message": "Your account allows 5 calls a minute. Retry in 41 seconds. Upgrade for higher limits: https://tradytics.com/docs/pricing."}, "request_id": "5b415ac3ea78"}
```


# Time and history

Every endpoint reads time the same way.

| Send | Get |
| --- | --- |
| Nothing | Live data, or the latest |
| `date=2026-11-05` | That session as it closed (New York date) |
| `from=2026-10-01&to=2026-11-05` | A range. Dates mean whole New York days; RFC 3339 times like `2026-11-05T15:30:00Z` cut inside a day |
| `at=2026-11-05T15:30:00Z` | The data as it stood at that moment, nothing after it (dealer positioning) |
| `since=60946937` | Rows after that `id`, oldest first: polling a live feed |

Each endpoint lists the ones it takes. `date` together with `from` or `to` answers `400 conflicting_parameters`.


# Data conventions

What the numbers and fields mean across every endpoint.

| Topic | Convention |
| --- | --- |
| Names | Full words in snake_case: `open_interest`, `premium_usd`. |
| Money | US dollars. Fields holding a dollar amount end in `_usd`. Prices (`price`, `mid_price`, `strike`, `open`, `close`) are dollars too. |
| Percent | A field ending in `_pct` is in percent: `2.5` means 2.5%. Every other fraction is a decimal: `iv` 0.42 is 42%, `weight` 0.07 is 7%. |
| Times | ISO 8601 in UTC: `2026-10-29T20:02:02Z`, named `time` or ending in `_at`. |
| Days | `date` and fields ending in `_date` are New York days, `YYYY-MM-DD`. |
| Options | `contract` is the OCC symbol (`NVDA261218C00150000`); `type` is `call` or `put`; `expiry` is a date. An aggregated flow order's `side` is `bought`, `sold` or `mid`; `aggression` runs from `-3` (well below bid) to `3` (well above ask). |
| Symbols | Upper-case tickers in the `symbol` parameter, comma-separated where a list is allowed. Share classes are merged: `GOOG` reads as `GOOGL`. Index options read `SPX`. |
| Missing | Optional or unpopulated fields return `null`, never `0`. |
| Freshness | `meta.as_of` gives the snapshot or response timestamp in ISO 8601 UTC. |
