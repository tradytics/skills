# Insiders

[Form 4 insider transactions](https://tradytics.com/learn/stock-market-data-api) by officers, directors and 10% owners, plus Schedule 13D/13G activist and major holder stakes.

## Insider trades

`GET /disclosures/insiders` (scope `research`, cursor-paged)

Every Form 4 transaction, newest filing first: [officers, directors and 10% owners](https://tradytics.com/learn/stock-market-data-api) buying, selling, exercising and receiving stock, live as filings arrive.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Tickers, comma separated, e.g. `AAPL,NVDA`. Default every company. |
| `type` | query | string | Comma separated: `buy`, `sell`, `grant`, `exercise`, `tax`, `gift`, `conversion`, `disposition`, `expiration`, `inheritance`, `other`. |
| `min_value` | query | number | Smallest `value_usd`, e.g. `1000000`. |
| `from` | query | string | Filed on or after, `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | Filed on or before. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `filed_at` | string | When the Form 4 was accepted, UTC. |
| `transaction_date` | string | Trade date, `YYYY-MM-DD`. |
| `symbol` | string | Company ticker symbol. |
| `company` | string | Company name as filed. |
| `cik` | integer | Company SEC CIK. |
| `insider` | string | Reporting insider name. |
| `insider_cik` | integer | Reporting insider SEC CIK. |
| `relationship` | string | Their ties to the company, e.g. `Chief Financial Officer`, `Director, 10% owner`. |
| `form` | string | `4` or `4/A`. |
| `security` | string | What was traded, e.g. `Common Stock`, `Stock Option (Right to Buy)`. |
| `derivative` | boolean | An option, unit or other derivative. |
| `transaction_code` | string | The SEC code, e.g. `P`, `S`, `A`, `M`, `F`. |
| `type` | string | The code in a word: `buy`, `sell`, `grant`, `exercise`, `tax`, `gift`, ... |
| `direction` | string | `acquired` or `disposed`. |
| `shares` | number | Shares (or derivative units) transacted. |
| `price` | number | Transaction price per share in USD. |
| `value_usd` | number | Shares times price. |
| `shares_owned_after` | number | Holding after the trade. |
| `ownership` | string | `direct` or `indirect`. |
| `rule_10b5_1` | boolean | The filing's Rule 10b5-1 trading plan flag. |
| `accession` | string | The Form 4 filing. |

## Activist stakes

`GET /disclosures/activists` (scope `research`, cursor-paged)

Schedule 13D (activist) and 13G (passive) filings of holders of 5% or more, newest first.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Tickers, comma separated, e.g. `AAPL,NVDA`. Default every company. |
| `form` | query | string | `13d` or `13g`. |
| `from` | query | string | Filed on or after, `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | Filed on or before. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `filed_at` | string | When it was accepted, UTC. |
| `symbol` | string | Company ticker symbol. |
| `company` | string | Company name as filed. |
| `cik` | integer | Company SEC CIK. |
| `filer` | string | Activist or major holder filer name. |
| `filer_cik` | integer | Filer SEC CIK. |
| `form` | string | `13D` or `13G`. |
| `amendment` | boolean | An amendment to an earlier filing. |
| `owned_pct` | number | Percent of the class owned. |
| `shares` | number | Shares owned. |
| `event_date` | string | Date of the event that required it, `YYYY-MM-DD`. |
| `cusip` | string | CUSIP of the class. |
| `accession` | string | The filing. |
