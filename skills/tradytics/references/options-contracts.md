# Options contracts

Listed expirations, the market-wide options contract screener with [greeks](https://tradytics.com/learn/options-greeks-explained), IV and vol/OI ratios, and [open interest](https://tradytics.com/learn/what-is-open-interest) by strike or expiry.

## Expirations

`GET /options/expirations` (scope `options`)

Every listed expiry, soonest first, with its contracts, strikes and [cycle](https://tradytics.com/learn/what-is-opex).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `AAPL`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `expiry` | string | Expiration, `YYYY-MM-DD`. |
| `dte` | integer | Calendar days to expiry. |
| `contracts` | integer | Calls and puts listed. |
| `strikes` | integer | Distinct strikes. |
| `cycle` | string | `monthly` (the third Friday), `quarterly` (a quarter's last weekday) or `weekly`. |

Request: `GET https://tradytics.com/api/public/v1/options/expirations?symbol=TSLA&apiKey=YOUR_API_KEY`

## Contracts

`GET /options/contracts` (scope `options`, cursor-paged)

Option contracts across US stocks, ETFs and indices at the latest close (or `date`'s), ranked by open interest, open interest change, IV, IV change or vol/OI ratio: the [options screener](https://tradytics.com/learn/options-market-data-api).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Comma-separated underlyings, up to 100. Default the whole market. |
| `sort` | query | string | `open_interest`, `open_interest_change`, `iv`, `iv_change` or `volume_to_open_interest`. Default `open_interest`. |
| `order` | query | string | `desc` or `asc`. Default `desc`. |
| `type` | query | string | `call` or `put`. |
| `expiry` | query | string | One expiry, `YYYY-MM-DD`. |
| `min_dte` | query | integer | Fewest days to expiry. |
| `max_dte` | query | integer | Most days to expiry. |
| `min_strike` | query | number | Lowest strike. |
| `max_strike` | query | number | Highest strike. |
| `min_otm_pct` | query | number | Least [out of the money](https://tradytics.com/learn/itm-atm-otm), % (negative is in the money). |
| `max_otm_pct` | query | number | Most out of the money, %. |
| `min_delta` | query | number | Lowest absolute delta, 0 to 1. |
| `max_delta` | query | number | Highest absolute delta, 0 to 1. |
| `min_open_interest` | query | integer | Least open interest. |
| `date` | query | string | A past session, `YYYY-MM-DD`: as it stood at the close. Default the latest. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `contract` | string | OCC symbol. |
| `symbol` | string | Underlying. |
| `type` | string | `call` or `put`. |
| `strike` | number | Strike. |
| `expiry` | string | Expiration, `YYYY-MM-DD`. |
| `dte` | integer | Calendar days to expiry. |
| `otm_pct` | number | Out of the money, % rounded to the nearest 0.5% (negative is in the money). |
| `open_interest` | integer | Open contracts as of the session before. |
| `open_interest_change` | integer | Change since the session before. |
| `volume_to_open_interest` | number | [Volume over open interest](https://tradytics.com/learn/volume-vs-open-interest). |
| `iv_change` | number | IV change since the session before. |
| `iv` | number | [Implied volatility](https://tradytics.com/learn/what-is-implied-volatility). Black-Scholes with carry estimated from put-call parity. |
| `delta, gamma, theta, vega` | number | [Greeks](https://tradytics.com/learn/options-greeks-explained); theta per day, vega per vol point. |

Request: `GET https://tradytics.com/api/public/v1/options/contracts?sort=open_interest&limit=5&apiKey=YOUR_API_KEY`

## Open interest

`GET /options/open-interest` (scope `options`, cursor-paged)

Call and put [open interest](https://tradytics.com/learn/what-is-open-interest) by strike or by expiry with the change since the session before, at the latest close (or `date`'s).

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Underlying, e.g. `AAPL`. Required. |
| `by` | query | string | `strike` or `expiry`. Default `strike`. |
| `expiry` | query | string | One expiry, `YYYY-MM-DD`. Default all. |
| `date` | query | string | A past session, `YYYY-MM-DD`: as it stood at the close. Default the latest. |
| `limit` | query | integer | Rows per page, up to 1000. Default `1000`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `strike` | number | Strike; null by expiry. |
| `expiry` | string | `YYYY-MM-DD`; null by strike across all expiries. |
| `call_open_interest, put_open_interest` | integer | Open contracts. |
| `call_open_interest_change, put_open_interest_change` | integer | Change since the session before. |

Request: `GET https://tradytics.com/api/public/v1/options/open-interest?symbol=SPY&by=expiry&apiKey=YOUR_API_KEY`
