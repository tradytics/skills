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
| `member, member_id` | string | The member and their Bioguide id, e.g. `P000197`. |
| `party` | string | `democrat`, `republican` or `independent`. |
| `state, district` | string | State and congressional district (e.g. `CA` and `11`). |
| `symbol, asset, asset_type` | string | What was traded, as reported. |
| `owner` | string | `self`, `spouse`, `joint` or `child`. |
| `type` | string | `buy`, `sell`, `exchange` or `other`. |
| `amount` | string | The range reported, e.g. `$1,001 - $15,000`. |
| `amount_min_usd, amount_max_usd` | number | Numeric dollar bounds of the disclosed range. |
| `transaction_date, disclosure_date` | string | `YYYY-MM-DD`. |
| `link` | string | The report. |

Request: `GET https://tradytics.com/api/public/v1/disclosures/congress?symbol=NVDA&apiKey=YOUR_API_KEY`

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
| `slug, name, party, state, chamber, start_date, as_of, last_trade_date` | string | Member slug, identity, chamber and track dates. |
| `volume_usd, positions, trades_count, top20_weight` | number | Disclosed stock trade dollar volume, current estimated holdings count, trades count and top 20 concentration. |
| `cagr, cagr_spy, return_1y, return_3y, return_5y, return_since, max_drawdown, years` | number | Copy-portfolio returns vs SPY (decimals). |
| `top_holdings[], top_buys[], top_sells[]` | array | Top 5 estimated holdings (`symbol`, `weight`) and 1Y top buys/sells (`symbol`, `estimated_usd`). |

Request: `GET https://tradytics.com/api/public/v1/disclosures/congress/portfolios?limit=10&apiKey=YOUR_API_KEY`

## Congress member portfolio

`GET /disclosures/congress/portfolios/{slug}` (scope `research`)

One Congress member's copy-portfolio stats, estimated current holdings and disclosed trades with post-disclosure returns vs SPY.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `slug` | path | string | Member slug, e.g. `nancy-pelosi`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `slug, name, party, state, chamber, start_date, as_of, last_trade_date` | string | Member identity and track dates. |
| `volume_usd, positions, trades_count, top20_weight` | number | Disclosed dollar volume and portfolio counts. |
| `cagr, cagr_spy, return_1y, return_3y, return_5y, return_since, max_drawdown, years` | number | Copy-portfolio returns vs SPY (decimals). |
| `top_holdings[], top_buys[], top_sells[]` | array | Top 5 holdings and 1Y top buys/sells. |
| `holdings[]` | array | Estimated current holdings: `symbol`, `name`, `weight`. |
| `trades[]` | array | Disclosed trades: `transaction_date`, `disclosure_date`, `symbol`, `type`, `option`, `amount`, `amount_min_usd`, `amount_max_usd`, `owner`, `return`, `spy_return`. |

Request: `GET https://tradytics.com/api/public/v1/disclosures/congress/portfolios/nancy-pelosi?apiKey=YOUR_API_KEY`
