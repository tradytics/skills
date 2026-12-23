# Volatility

[Implied](https://tradytics.com/learn/what-is-implied-volatility) against realized volatility for every optionable stock and ETF: [IV rank](https://tradytics.com/learn/iv-rank-vs-iv-percentile), term structure, skew, expected moves and a daily history.

## Volatility

`GET /options/volatility` (scope `options`)

One symbol's 30-day ATM IV against its past year and its realized vol, [the ATM term structure, 25-delta skew](https://tradytics.com/learn/options-volatility-surface) and the moves options price. Live in regular hours until the close is stored (about 16:25 New York), then that close.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `AAPL`. Required. |
| `date` | query | string | A past session, `YYYY-MM-DD`: as it stood at the close. Default the latest. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Underlying. |
| `date` | string | Session, `YYYY-MM-DD`. |
| `underlying_price` | number | Underlying price (Pro and Enterprise for stocks/ETFs; all plans for indices `SPX`, `NDX`, `RUT`, `VIX`). |
| `atm_iv_30d` | number | 30-day constant-maturity at-the-money IV. |
| `iv_rank` | number | Where `atm_iv_30d` sits between the past year's low (0) and high (1). |
| `iv_percentile` | number | [Share of the past year's sessions with lower](https://tradytics.com/learn/iv-rank-vs-iv-percentile) `atm_iv_30d`. |
| `realized_vol_20d` | number | 20-session close-to-close realized volatility, annualized. |
| `realized_vol_30d` | number | 30-session close-to-close realized volatility, annualized. |
| `vrp` | number | `atm_iv_30d` minus `realized_vol_30d`. |
| `expected_move` | object | The one-standard-deviation [expected move](https://tradytics.com/learn/what-is-the-expected-move) to the next expiry: `expiry`, `dte`, `move_pct` (plus `move_usd` on Pro, Enterprise and index underlyings). |
| `earnings_move` | object | The [expected move around earnings](https://tradytics.com/learn/what-is-the-expected-move) through the first expiry covering the next report (`earnings_date`, `expiry`, `dte`, `move_pct`, plus `move_usd` on Pro and Enterprise). |
| `term[]` | array | `expiry`, `dte`, `atm_iv`. |
| `skew[]` | array | `expiry`, `dte`, `put_25d_iv`, `call_25d_iv`, `skew` (put minus call). |

## Volatility history

`GET /options/volatility/history` (scope `options`, cursor-paged)

Daily 30-day ATM IV with [IV rank, IV percentile](https://tradytics.com/learn/iv-rank-vs-iv-percentile) and realized volatility, oldest first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `AAPL`. Required. |
| `from` | query | string | First day, `YYYY-MM-DD`. Default a year before `to`. |
| `to` | query | string | Last day, `YYYY-MM-DD`. Default today. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `date` | string | Session, `YYYY-MM-DD`. |
| `close` | number | Underlying session close (Pro and Enterprise, plus index underlyings on all plans). |
| `atm_iv_30d` | number | 30-day constant-maturity at-the-money IV. |
| `iv_rank` | number | Where `atm_iv_30d` sits between the past year's low (0) and high (1). |
| `iv_percentile` | number | [Share of the past year's sessions with lower](https://tradytics.com/learn/iv-rank-vs-iv-percentile) `atm_iv_30d`. |
| `realized_vol_20d` | number | 20-session close-to-close realized volatility, annualized. |
| `realized_vol_30d` | number | 30-session close-to-close realized volatility, annualized. |
