# AI Fund

The [AI Fund](https://tradytics.com/fund) selects calls and puts from [Signals](https://tradytics.com/signals). Read its model portfolio, recent notes and trade history. Earlier records can include stock positions.

## The fund

`GET /fund` (scope `fund`)

[Exposure](https://tradytics.com/learn/tradytics-ai-fund), open positions and the latest 20 posts and letters. Use the trades endpoint for individual fills.

| Field | Type | Description |
| --- | --- | --- |
| `started_date` | string | Fund inception date (`YYYY-MM-DD`). |
| `total_return` | number | Portfolio return since inception, including earlier strategies. A value of 0.025 means 2.5%. |
| `exposure` | object | `names`, `net_delta`, `gross_delta`, `beta_adjusted_net_delta`, `largest_name_gross_delta`, `largest_sector_gross_delta`, `theta_per_day`, `vega_per_vol_point`, `premium_long`, `premium_short` (fractions of the fund) and `sectors` (`name`, `net_delta`, `gross_delta`). |
| `positions[]` | array | Open trades as in Fund trades, without fills. |
| `posts[]` | array | `id`, `time`, `kind` (`post` or `letter`), `trade_id`, `title`, `markdown`, newest first. |

## Fund trades

`GET /fund/trades` (scope `fund`, cursor-paged)

Every trade, open and closed, newest first. See [how the fund picks trades](https://tradytics.com/learn/how-the-tradytics-ai-fund-picks-trades).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `status` | query | string | `open` or `closed`. |
| `symbol` | query | string | One ticker. |
| `limit` | query | integer | Rows per page, up to 200. Default `50`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique trade identifier. |
| `title` | string | Trade headline. |
| `symbols` | array | Underlying ticker symbols involved in the trade. |
| `status` | string | Trade status (`open` or `closed`). |
| `direction` | string | Directional bias. A bearish (`short`) signal can correspond to a purchased put. Check each fill for the trade side. |
| `opened_at` | string | Entry timestamp, ISO 8601 UTC. |
| `closed_at` | string | Exit timestamp, ISO 8601 UTC. Null while open. |
| `catalyst` | string | Signal pattern for trades selected from Signals, or the original catalyst for earlier trades. |
| `idea_title` | string | Underlying trade idea title. |
| `post_title` | string | Title of the associated portfolio note. |
| `net_premium` | number | Net premium paid (negative when collected) as a fraction of the fund. |
| `max_loss` | number | Maximum loss at expiry as a fraction of the fund. |
| `loss_unbounded` | boolean | Whether the loss has no cap. |
| `legs[]` | array | `name`, `contract`, `symbol`, `type`, `strike`, `expiry`, `side` (`long` or `short`), `quantity`, `entry_price`, `mid` (plus `bid` and `ask` on option legs for Plus, Pro and Enterprise). |
| `fills[]` | array | `name`, `contract`, `symbol`, `type`, `strike`, `expiry`, `side` (`bought` or `sold`), `quantity`, `price`, `time`. |
