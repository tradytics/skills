# Probabilities

Live finance markets on [Kalshi and Polymarket](https://tradytics.com/learn/tradytics-probabilities), historical outcome probabilities, the S&P 500 outlook and the settled market archive.

## List questions

`GET /probabilities` (scope `probabilities`, cursor-paged)

Every [live question](https://tradytics.com/learn/prediction-market-data-api) with a tight book and trades in the last day, with its leading outcomes.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `group` | query | string | `close`, `range`, `hit` or `earnings`. |
| `symbol` | query | string | One underlying, e.g. `SPX`, `NDX`, `NVDA`. |
| `limit` | query | integer | Rows per page, up to 1000. Omit to return all rows. |
| `cursor` | query | string | `next_cursor` from the previous page. Start again if the live question list changes. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique prediction question identifier. |
| `title` | string | Human-readable question title. |
| `group` | string | Question category (`close`, `range`, `hit`, or `earnings`). |
| `source` | string | `kalshi` or `polymarket`. |
| `symbol` | string | Underlying ticker symbol, e.g. `SPX` or `NVDA`. |
| `name` | string | Underlying name. |
| `resolves_at` | string | Resolution timestamp, ISO 8601 UTC. |
| `underlying_price` | number | Underlying price (all plans for indices `SPX`, `NDX`, `RUT`, `VIX`; Pro and Enterprise for single stocks; null for single stocks on derived tiers). |
| `report_date` | string | Earnings questions: scheduled report date (`YYYY-MM-DD`). Null otherwise. |
| `report_timing` | string | Earnings questions: `before_open` or `after_close`. Null otherwise. |
| `outcomes[]` | array | `market` (Kalshi ticker or Polymarket condition id), `label`, `kind`, `level`, `level_high`, `resolves_at`, `chance` (0.62 is 62%). |
| `distribution` | object | `kind` and `bins` (`low`, `high`, `chance`): the crowd's distribution of the outcome. |

## Question

`GET /probabilities/{id}` (scope `probabilities`)

One open question with every outcome, and for an [earnings question](https://tradytics.com/learn/tradytics-probabilities) the stock's past reports and moves.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `id` | path | string | A question's `id`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique prediction question identifier. |
| `title` | string | Human-readable question title. |
| `group` | string | Question category (`close`, `range`, `hit`, or `earnings`). |
| `source` | string | `kalshi` or `polymarket`. |
| `symbol` | string | Underlying ticker symbol, e.g. `SPX` or `NVDA`. |
| `name` | string | Underlying name. |
| `resolves_at` | string | Resolution timestamp, ISO 8601 UTC. |
| `underlying_price` | number | Underlying price (all plans for indices `SPX`, `NDX`, `RUT`, `VIX`; Pro and Enterprise for single stocks; null for single stocks on derived tiers). |
| `report_date` | string | Earnings questions: scheduled report date (`YYYY-MM-DD`). Null otherwise. |
| `report_timing` | string | Earnings questions: `before_open` or `after_close`. Null otherwise. |
| `outcomes[]` | array | `market` (Kalshi ticker or Polymarket condition id), `label`, `kind`, `level`, `level_high`, `resolves_at`, `chance` (0.62 is 62%). |
| `distribution` | object | `kind` and `bins` (`low`, `high`, `chance`): the crowd's distribution of the outcome. |
| `reports` | object | Earnings questions: `beats` of `rated`, `up`, `median_move_pct`, and `rows` (`date`, `eps`, `eps_estimate`, `beat`, `surprise_pct`, `move_pct`). |

## Outcome history

`GET /probabilities/{id}/history` (scope `probabilities`)

One outcome's [chance through time](https://tradytics.com/learn/prediction-market-data-api), live or settled: the last trade in each hour or day.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `id` | path | string | A question's `id`, or a settled market's `id`. Required. |
| `market` | query | string | One of the question's outcomes (its `market`). Default its first. |
| `interval` | query | string | `hour` or `day`. Default `hour`. |
| `from` | query | string | Earliest, `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | Latest, `YYYY-MM-DD` or an RFC 3339 time. |

| Field | Type | Description |
| --- | --- | --- |
| `question` | string | Parent question id. |
| `market` | string | Outcome market identifier (Kalshi ticker or Polymarket condition id). |
| `outcome` | string | Human-readable outcome label. |
| `interval` | string | `hour` or `day`. |
| `points[]` | array | `time` (UTC) and `chance`. |

## S&P 500 outlook

`GET /probabilities/outlook` (scope `probabilities`)

[Where Kalshi and Polymarket put the S&P 500](https://tradytics.com/learn/what-do-prediction-markets-say-about-the-sp-500) at each date they price, from the next close to year end, and the last 30 sessions' 10 AM calls on the S&P 500 and Nasdaq-100 against the close.

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Index symbol (`SPX`). |
| `price` | number | Current S&P 500 level. |
| `horizons[]` | array | `resolves_at`, `horizon` (`close`, `week`, `month`, `year`), `basis` (`close` or `touch`), `levels` (`level`, `chance_at_or_above`). |
| `track[]` | array | `symbol` (`SPX` or `NDX`), `date`, `called_low`, `called_middle`, `called_high` (the crowd at 10 AM) and `close`. |

## Settled markets

`GET /probabilities/settled` (scope `probabilities`, cursor-paged)

Settled [finance markets on Kalshi and Polymarket](https://tradytics.com/learn/kalshi-data-api), most recently closed first. Defaults to the last 30 days unless `series` is specified.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `source` | query | string | `kalshi` or `polymarket`. Default `kalshi`. |
| `series` | query | string | A Kalshi series (`KXINXU`, the S&P 500 close) or a Polymarket event id. |
| `category` | query | string | A Kalshi category (`Financials`, `Economics`) or a Polymarket tag (`stocks`, `economy`, `fed`). |
| `from` | query | string | Closed on or after, `YYYY-MM-DD`. |
| `to` | query | string | Closed on or before, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Settled market identifier. |
| `source` | string | `kalshi` or `polymarket`. |
| `series` | string | Kalshi series ticker or Polymarket event identifier. |
| `category` | string | Market category or tag. |
| `title` | string | Market title. |
| `event_title` | string | Polymarket parent event title. Null on Kalshi. |
| `outcomes` | array | Polymarket outcome labels. Null on Kalshi. |
| `outcome` | string | Kalshi `yes` outcome label. |
| `strike_type` | string | Kalshi strike structure (e.g. `greater`, `between`). |
| `floor` | number | Kalshi lower strike bound. Null when unbounded below. |
| `cap` | number | Kalshi upper strike bound. Null when unbounded above. |
| `opened_at` | string | Market open timestamp, ISO 8601 UTC. |
| `closed_at` | string | Market close timestamp, ISO 8601 UTC. |
| `settled_at` | string | Settlement timestamp, ISO 8601 UTC. |
| `result` | string | Kalshi `yes` or `no`; Polymarket the winning outcome. |
| `settled_value` | number | Kalshi: the value it settled on. |
