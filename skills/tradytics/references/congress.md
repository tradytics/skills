# Congress

[Stock trades disclosed by members of the House and Senate](https://tradytics.com/learn/stock-market-data-api) and tracked Congress member copy portfolios with returns vs SPY.

## Congress trades

`GET /disclosures/congress` (scope `research`, cursor-paged)

[Stock trades members of the House and Senate disclosed](https://tradytics.com/learn/stock-market-data-api), newest disclosure first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Tickers, comma separated, e.g. `AAPL,NVDA`. Default every company. |
| `chamber` | query | string | `house` or `senate`. |
| `type` | query | string | Comma separated: `buy`, `sell`, `exchange`, `other`. |
| `from` | query | string | Disclosed on or after, `YYYY-MM-DD`. |
| `to` | query | string | Disclosed on or before, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `chamber` | string | `house` or `senate`. |
| `member` | string | Congress member name. |
| `member_id` | string | Congressional Bioguide identifier, e.g. `P000197`. |
| `party` | string | `democrat`, `republican` or `independent`. |
| `state` | string | Two-letter US state code, e.g. `CA`. |
| `district` | string | Congressional district code (e.g. `11`). Null for senators. |
| `symbol` | string | Stock ticker symbol. |
| `asset` | string | Asset description as disclosed. |
| `asset_type` | string | Disclosed asset type classification. |
| `owner` | string | `self`, `spouse`, `joint` or `child`. |
| `type` | string | `buy`, `sell`, `exchange` or `other`. |
| `amount` | string | Reported dollar range string, e.g. `$1,001 - $15,000`. |
| `amount_min_usd` | number | Lower numeric bound of the disclosed dollar range, USD. |
| `amount_max_usd` | number | Upper numeric bound of the disclosed dollar range, USD. |
| `transaction_date` | string | Trade execution date (`YYYY-MM-DD`). |
| `disclosure_date` | string | Public disclosure filing date (`YYYY-MM-DD`). |
| `link` | string | Source disclosure report URL. |

## Congress portfolios

`GET /disclosures/congress/portfolios` (scope `research`, cursor-paged)

Tracked Congress member copy portfolios ranked by CAGR or disclosed stock volume, with returns vs SPY and recent top buys and sells.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `chamber` | query | string | `house` or `senate`. Default both. |
| `sort` | query | string | `cagr`, `return_1y`, `return_3y`, `return_since` or `volume_usd`. Default `cagr`. |
| `limit` | query | integer | Rows per page, up to 100. Default `50`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `slug` | string | URL-safe member slug, e.g. `nancy-pelosi`. |
| `name` | string | Member full name. |
| `party` | string | Political party (`democrat`, `republican`, or `independent`). |
| `state` | string | Two-letter US state code. |
| `chamber` | string | Congressional chamber (`house` or `senate`). |
| `start_date` | string | Tracking inception date (`YYYY-MM-DD`). |
| `as_of` | string | Latest portfolio valuation date (`YYYY-MM-DD`). |
| `last_trade_date` | string | Date of the member's latest disclosed trade (`YYYY-MM-DD`). |
| `volume_usd` | integer | Total disclosed stock trade dollar volume in USD. |
| `positions` | integer | Current estimated open holdings count. |
| `trades_count` | integer | Total disclosed stock trades counted. |
| `top20_weight` | number | Combined portfolio weight of the top 20 holdings, decimal. |
| `cagr` | number | Compound annual growth rate of the copy portfolio, decimal. |
| `cagr_spy` | number | SPY compound annual growth rate over the same window, decimal. |
| `return_1y` | number | Trailing 1-year return, decimal. |
| `return_3y` | number | Trailing 3-year cumulative return, decimal. |
| `return_5y` | number | Trailing 5-year cumulative return, decimal. |
| `return_since` | number | Cumulative return since `start_date`, decimal. |
| `max_drawdown` | number | Maximum peak-to-trough drawdown, decimal. |
| `years` | number | Length of the tracked performance history in years. |
| `top_holdings[]` | array | Top 5 estimated holdings (`symbol`, `weight`). |
| `top_buys[]` | array | Largest 1-year estimated buys (`symbol`, `estimated_usd`). |
| `top_sells[]` | array | Largest 1-year estimated sells (`symbol`, `estimated_usd`). |

## Congress member portfolio

`GET /disclosures/congress/portfolios/{slug}` (scope `research`)

One Congress member's copy-portfolio stats, estimated current holdings and disclosed trades with post-disclosure returns vs SPY.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `slug` | path | string | Member slug, e.g. `nancy-pelosi`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `slug` | string | URL-safe member slug, e.g. `nancy-pelosi`. |
| `name` | string | Member full name. |
| `party` | string | Political party (`democrat`, `republican`, or `independent`). |
| `state` | string | Two-letter US state code. |
| `chamber` | string | Congressional chamber (`house` or `senate`). |
| `start_date` | string | Tracking inception date (`YYYY-MM-DD`). |
| `as_of` | string | Latest portfolio valuation date (`YYYY-MM-DD`). |
| `last_trade_date` | string | Date of the member's latest disclosed trade (`YYYY-MM-DD`). |
| `volume_usd` | integer | Total disclosed stock trade dollar volume in USD. |
| `positions` | integer | Current estimated open holdings count. |
| `trades_count` | integer | Total disclosed stock trades counted. |
| `top20_weight` | number | Combined portfolio weight of the top 20 holdings, decimal. |
| `cagr` | number | Compound annual growth rate of the copy portfolio, decimal. |
| `cagr_spy` | number | SPY compound annual growth rate over the same window, decimal. |
| `return_1y` | number | Trailing 1-year return, decimal. |
| `return_3y` | number | Trailing 3-year cumulative return, decimal. |
| `return_5y` | number | Trailing 5-year cumulative return, decimal. |
| `return_since` | number | Cumulative return since `start_date`, decimal. |
| `max_drawdown` | number | Maximum peak-to-trough drawdown, decimal. |
| `years` | number | Length of the tracked performance history in years. |
| `top_holdings[]` | array | Top 5 estimated holdings (`symbol`, `weight`). |
| `top_buys[]` | array | Largest 1-year estimated buys (`symbol`, `estimated_usd`). |
| `top_sells[]` | array | Largest 1-year estimated sells (`symbol`, `estimated_usd`). |
| `holdings[]` | array | Estimated current holdings: `symbol`, `name`, `weight`. |
| `trades[]` | array | Disclosed trades: `transaction_date`, `disclosure_date`, `symbol`, `type`, `option`, `amount`, `amount_min_usd`, `amount_max_usd`, `owner`, `return`, `spy_return`. |
