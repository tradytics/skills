# Your account

Your [linked brokerage portfolio](https://tradytics.com/learn/tradytics-portfolio-tracker), backtests, dashboards and watchlists, scoped privately to your account.

## Your portfolio

`GET /account/portfolio` (scope `account`)

Your [linked brokerage accounts](https://tradytics.com/learn/tradytics-portfolio-tracker), read only: holdings, options and recent orders, in each account's currency.

| Field | Type | Description |
| --- | --- | --- |
| `connected` | boolean | Whether a brokerage link is active. |
| `syncing` | boolean | Whether a brokerage sync is currently running. |
| `synced_at` | string | Last completed brokerage sync timestamp, UTC. |
| `accounts[]` | array | `id`, `broker`, `name`, `currency`, `value`, `cash`, `buying_power`, `disabled`, `duplicate` (a brokerage listed twice), `synced_at`. |
| `stocks[]` | array | `account_id`, `symbol`, `name`, `kind`, `sector`, `quantity`, `price`, `average_cost`, `value`, `cost`, `pnl`, `pnl_pct`, `day_change`, `day_change_pct`, `currency`. |
| `options[]` | array | `account_id`, `contract`, `symbol`, `type`, `strike`, `expiry`, `days_to_expiry`, `contracts`, `multiplier`, `price`, `average_cost`, `value`, `cost`, `pnl`, `pnl_pct`, `underlying_price`, `underlying_change_pct`. |
| `orders[]` | array | The latest 80 order legs: `id`, `account_id`, `time`, `status`, `open`, `action`, `symbol`, `type`, `strike`, `expiry`, `quantity`, `filled`, `price`, `order_type`. |

## Your trades

`GET /account/portfolio/trades` (scope `account`)

Closed [round-trip trades](https://tradytics.com/learn/tradytics-portfolio-tracker) across your linked brokerage accounts, newest first, with dividends and fees per account.

| Field | Type | Description |
| --- | --- | --- |
| `since_date` | string | Start date of the returned trade window. |
| `unmatched_closes` | integer | Closing trades carried over from prior positions. |
| `income` | object | Per account id: `dividends` and `fees`. |
| `trips[]` | array | `id`, `account_id`, `kind`, `symbol`, `type`, `strike`, `expiry`, `side`, `quantity`, `opened_date`, `closed_date`, `open_price`, `close_price`, `pnl`, `pnl_pct`, `days_held`. |

## Your factors

`GET /account/portfolio/factors` (scope `account`)

Your book's [risk decomposition](https://tradytics.com/learn/tradytics-portfolio-factors), beta, value at risk, tracking error, stress-test crash replays, and return attribution across market, sectors, styles and stock selection.

| Field | Type | Description |
| --- | --- | --- |
| `model_date` | string | Factor model date (`YYYY-MM-DD`). |
| `value` | number | Total modeled portfolio value in USD. |
| `cash` | number | Cash balance included in the portfolio, USD. |
| `risk` | object | `volatility`, `beta`, `value_at_risk_95_1d`, `tracking_error`, `long`, `short`, `cash_share`, and the risk shares `market_share`, `sector_share`, `style_share`, `interaction_share`, `specific_share`. |
| `factors[]` | array | `factor`, `name`, `group`, `exposure`, `volatility`, `risk_share`, `active_exposure`, `tracking_error_share`. |
| `holdings[]` | array | `symbol`, `name`, `value`, `weight`, `options`, `beta`, `volatility`, `specific_volatility`, `risk_share`, `specific_risk_share`, `tracking_error_share`, `marginal_risk`, `sector`, `industry`, `kind`, `country`; `others` counts small holdings merged into one row. |
| `not_modeled[]` | array | `symbol` and `value` of additional holdings tracked outside the equity factor model. |
| `stress_tests[]` | array | `name`, `story`, `start_date`, `end_date`, `sp500_return`, `portfolio_return`, `market_part`, `other_part`, `change` (in money). |
| `attribution[]` | array | `window` (`1D` to `1Y`), `days`, `portfolio_return`, `sp500_return`, `market_part`, `style_part`, `sector_part`, `specific_part`, `options_part`. |

## Portfolio vs market

`GET /account/portfolio/versus` (scope `account`)

Your portfolio compared metric by metric (valuation, margins, growth, leverage, volatility, options flow and dark pool) against the cap-weighted US market and its median stock.

| Field | Type | Description |
| --- | --- | --- |
| `as_of` | string | Base market scan date (`YYYY-MM-DD`). |
| `empty` | boolean | Whether the linked portfolio currently has no modeled equity holdings. |
| `metrics[]` | array | `metric`, `portfolio`, `market` (cap-weighted US market), `typical` (median stock) and `coverage` (share of portfolio weight covered, decimal). |
| `holdings[]` | array | `symbol`, `weight`, `fund` (whether looked through as an ETF/fund) and `values` (per-metric readings). |
| `unmodeled` | object | `symbols` and `weight` of non-equity holdings (bonds, commodities, crypto) tracked separately from company ratios. |

## Your backtests

`GET /account/backtests` (scope `account`)

Your [backtests](https://tradytics.com/learn/tradytics-backtester), the latest first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `q` | query | string | Only backtests whose title or messages mention this. |
| `limit` | query | integer | Rows, up to 200. Default `50`. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Unique backtest identifier. |
| `title` | string | Backtest title. |
| `messages` | integer | Number of messages in the backtest conversation. |
| `updated_at` | string | Last activity timestamp, UTC. |
| `match` | string | With `q`: matching snippet around the first hit. Null otherwise. |

## A backtest

`GET /account/backtests/{id}` (scope `account`)

One [backtest](https://tradytics.com/learn/tradytics-backtester): the conversation and every run it made.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `id` | path | integer | A backtest's `id`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Unique backtest identifier. |
| `title` | string | Backtest title. |
| `messages[]` | array | `role`, `content`, `time`. |
| `runs[]` | array | `run_id`, `name`, `summary`, `spec`; `stats` (`strategy` and `benchmark`: `total_return`, `cagr`, `volatility`, `sharpe`, `sortino`, `max_drawdown`, `max_drawdown_start`, `max_drawdown_end`, `best_year`, `worst_year`; `start_date`, `end_date`, `fills`, `round_trips`, `win_rate`, `beta`, `fees_usd`); `equity` (`date`, `equity_usd`, `benchmark_usd`); `round_trips` (`symbol`, `entry_date`, `exit_date`, `shares`, `entry_price`, `exit_price`, `pnl_usd`, `return`, `days_held`, `exit_reason`). |

## Your dashboards

`GET /account/dashboards` (scope `account`)

Your [dashboards](https://tradytics.com/learn/tradytics-custom-dashboards).

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Unique dashboard identifier. |
| `name` | string | Dashboard display name. |
| `revision` | integer | Revision number incremented on every save. |
| `updated_at` | string | Last save timestamp, UTC. |
| `widgets` | integer | Number of widgets on the dashboard. |
| `copied_from` | string | Public dashboard slug it was copied from, if any. |

## A dashboard

`GET /account/dashboards/{id}` (scope `account`)

One dashboard's [layout](https://tradytics.com/learn/how-to-build-an-options-trading-dashboard) on a 12-column grid.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `id` | path | integer | A dashboard's `id`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `id` | integer | Unique dashboard identifier. |
| `name` | string | Dashboard display name. |
| `revision` | integer | Revision number incremented on every save. |
| `updated_at` | string | Last save timestamp, UTC. |
| `widgets[]` | array | `id`, `widget`, `symbol`, `link_group`, `x`, `y`, `width`, `height`, `auto_height`, `options`. |
| `links[]` | array | `link_group` and the `symbol` its widgets share. |

## Your watchlists

`GET /account/watchlists` (scope `account`)

Your watchlists, the default first, each with its symbols in the order added.

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | The list. |
| `default` | boolean | Whether it is your default list. |
| `symbols` | array | Its tickers. |
