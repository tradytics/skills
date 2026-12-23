# Calendar

[Earnings reports](https://tradytics.com/learn/stock-market-data-api) and economic releases, past and ahead.

## Earnings calendar

`GET /calendar/earnings` (scope `market`, cursor-paged)

Reports by date then company size, with [estimates and results](https://tradytics.com/learn/stock-market-data-api). Actuals use the same filed figures and verified releases as `/fundamentals/earnings`. Without `symbol`, every US listing in the range, past or ahead (default the next 7 days, up to 93 a call); with it, the company's whole history, newest first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | One ticker. |
| `from` | query | string | First day, `YYYY-MM-DD`. Default today. |
| `to` | query | string | Last day, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Stock ticker symbol. |
| `name` | string | Company short name. |
| `date` | string | Earnings report date in New York time (`YYYY-MM-DD`). |
| `timing` | string | `before_open`, `after_close` or `unknown`. |
| `confirmed` | boolean | Whether the company confirmed this date via press release, filing, or investor site. |
| `fiscal_period_end` | string | Last day of the reported fiscal quarter (`YYYY-MM-DD`). |
| `eps_estimate` | number | Consensus EPS estimate in USD. |
| `eps_actual` | number | Reported actual EPS in USD. Null before release. |
| `revenue_estimate_usd` | integer | Consensus expected revenue in USD. |
| `revenue_actual_usd` | integer | Reported actual revenue in USD. Null before release. |
| `market_cap_usd` | integer | Company market capitalization in USD. |

## Economic calendar

`GET /calendar/economic` (scope `market`, cursor-paged)

Economic releases and central bank events by time, with consensus estimates, prior readings and actuals. Defaults to the US from yesterday through a week ahead, up to 93 days per call.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `country` | query | string | Two-letter country code, `EU`, or `all`. Default `US`. |
| `impact` | query | string | `low`, `medium` or `high`. |
| `from` | query | string | First day, `YYYY-MM-DD`. Default yesterday. |
| `to` | query | string | Last day, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `time` | string | Release timestamp, ISO 8601 UTC. |
| `country` | string | Two-letter country code or `EU`. |
| `currency` | string | Currency code associated with the release (e.g. `USD`). |
| `event` | string | Release name, e.g. `Nonfarm Payrolls (Oct)`. |
| `impact` | string | `low`, `medium`, `high` or null. |
| `actual` | number | Reported actual reading. Null before release. |
| `estimate` | number | Consensus estimate. |
| `previous` | number | Prior period reading. |
| `change` | number | Absolute change from the prior reading. |
| `change_pct` | number | Percentage change from the prior reading. |
| `unit` | string | Measurement unit, e.g. `%` or `K`. |
