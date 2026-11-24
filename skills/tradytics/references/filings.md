# Filings

List recent SEC filings, read filing sections as text, and search indexed passages by meaning. See how [Tradytics Research](https://tradytics.com/learn/tradytics-research-pages) uses filed reports.

## List filings

`GET /filings` (scope `research`, cursor-paged)

Filings newest first, for the whole market or a few companies, by form, 8-K item and date.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `symbol` | query | string | Tickers, comma separated, e.g. `AAPL,NVDA`. Default every filer. |
| `form` | query | string | Form types, comma separated, e.g. `10-K,10-Q,8-K`, `4`, `SCHEDULE 13D`. |
| `item` | query | string | 8-K items, comma separated, e.g. `2.02` (results), `5.02` (officers and directors). |
| `from` | query | string | Filed on or after, `YYYY-MM-DD` or an RFC 3339 time. |
| `to` | query | string | Filed on or before. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `accession` | string | Accession number, the filing's id. |
| `symbol` | string | Ticker of the company it is about, null for a filer without one. |
| `cik` | integer | SEC CIK of that company. |
| `company` | string | Name as filed. |
| `form` | string | Form type, e.g. `10-K`, `8-K/A`. |
| `filed_at` | string | When EDGAR accepted it, UTC. |
| `period_of_report` | string | Period it covers, `YYYY-MM-DD`. |
| `items` | array | 8-K items, e.g. `["2.02", "9.01"]`. |
| `description` | string | What it is: the form, or an 8-K's items in words. |
| `url` | string | The filing on EDGAR. |
| `document_url` | string | Its main document. |

Request: `GET https://tradytics.com/api/public/v1/filings?symbol=AAPL&form=10-K%2C10-Q%2C8-K&apiKey=YOUR_API_KEY`

## Search filings

`GET /filings/search` (scope `research`, cursor-paged)

Find [SEC filings](https://tradytics.com/learn/tradytics-research-pages) by meaning. Each result includes the best matching passage in that EDGAR document. The five-year index covers 10-K, 10-Q, and 8-K filings that report Item 2.02 results, including amendments. During backfill, search covers completed issuers and `meta.coverage.complete` is false.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `q` | query | string | A question or topic in plain language, 2 to 1,000 characters. Required. |
| `symbol` | query | string | Tickers, comma separated, e.g. `AAPL,NVDA`. Omit to search all indexed issuers. |
| `form` | query | string | Form types, comma separated, e.g. `10-K,10-Q,8-K`. Omit for all indexed forms. |
| `from` | query | string | First filing date, inclusive, `YYYY-MM-DD`. |
| `to` | query | string | Last filing date, inclusive, `YYYY-MM-DD`. |
| `limit` | query | integer | Rows per page, up to 100. Default `25`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `accession` | string | SEC accession number. |
| `symbol` | string | Ticker for the issuer. |
| `cik` | integer | SEC issuer identifier. |
| `company` | string | Issuer name when available. |
| `form` | string | Form type of the filing. |
| `filed_date` | string | Filing date, `YYYY-MM-DD`. |
| `document_type` | string | SEC document type, e.g. `10-K` or `EX-99.1`. |
| `description` | string | Description of the document when available. |
| `url` | string | Source document on EDGAR. |
| `filing_url` | string | Filing index on EDGAR. |
| `passage` | string | Best matching text from this document, or null if the text is unavailable. |
| `meta.total` | integer | Number of distinct documents available to page through for this search. |
| `meta.coverage` | object | Pinned index dates in `from` and `to`, inclusive, and `complete`, which indicates whether the backfill is complete. |

Request: `GET https://tradytics.com/api/public/v1/filings/search?q=How%20does%20Apple%20manage%20supply%20chain%20risks%3F&symbol=AAPL&form=10-K&limit=3&apiKey=YOUR_API_KEY`

## Filing

`GET /filings/{accession}` (scope `research`)

One filing with every document and exhibit in it.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `accession` | path | string | Accession number, e.g. `0000320193-25-000079`. Required. |

| Field | Type | Description |
| --- | --- | --- |
| `accession` | string | Accession number, the filing's id. |
| `symbol` | string | Ticker of the company it is about, null for a filer without one. |
| `cik` | integer | SEC CIK of that company. |
| `company` | string | Name as filed. |
| `form` | string | Form type, e.g. `10-K`, `8-K/A`. |
| `filed_at` | string | When EDGAR accepted it, UTC. |
| `period_of_report` | string | Period it covers, `YYYY-MM-DD`. |
| `items` | array | 8-K items, e.g. `["2.02", "9.01"]`. |
| `description` | string | What it is: the form, or an 8-K's items in words. |
| `url` | string | The filing on EDGAR. |
| `document_url` | string | Its main document. |
| `documents[]` | array | `sequence`, `type` (e.g. `10-K`, `EX-99.1`, `EX-101.INS`), `description`, `url`, and `size_bytes` when available. |

Request: `GET https://tradytics.com/api/public/v1/filings/0000320193-25-000079?apiKey=YOUR_API_KEY`

## Filing sections

`GET /filings/{accession}/sections` (scope `research`)

Sections of a 10-K, 10-Q or 8-K as plain text. A section asked for the first time can answer `warming_up` for a few seconds.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `accession` | path | string | Accession number, e.g. `0000320193-25-000079`. Required. |
| `section` | query | string | Comma separated. 10-K and 10-Q: `business`, `risk_factors`, `mda`, `market_risk`, `financial_statements`, `legal_proceedings`, `controls`, `cybersecurity`, `properties`, `market_for_equity`, `other_information`, `exhibits` and the other items by name. 8-K: items like `2.02`. Default business, risk factors and MD&A of a 10-K, MD&A and risk factors of a 10-Q, the items of an 8-K. |

| Field | Type | Description |
| --- | --- | --- |
| `section` | string | Its name, e.g. `risk_factors` or `2.02`. |
| `title` | string | Its heading, e.g. `Risk factors`. |
| `text` | string | The section's text. |

Request: `GET https://tradytics.com/api/public/v1/filings/0000320193-25-000079/sections?section=risk_factors&apiKey=YOUR_API_KEY`
