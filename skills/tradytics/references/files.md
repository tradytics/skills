# Parquet flat files

Bulk ZSTD-compressed Apache Parquet archives for backtesting and quantitative research across options flow, dark pool, dealer positioning, stock perpetuals, prediction markets, SEC fundamentals, insiders, congressional disclosures, ETFs, operating KPIs, signals, crowd positioning, and the AI Fund.

## S3-compatible endpoint (recommended for bulk & globs)

Query multi-year archives in one SQL statement or mirror datasets with standard S3 tools using `https://files.tradytics.com` and bucket `flatfiles`. Authenticate with your Tradytics API key prefix (`tdy_...`, first 12 characters) as `AWS_ACCESS_KEY_ID` and your full API key as `AWS_SECRET_ACCESS_KEY` (or pass your full API key for both).

```python
import duckdb

con = duckdb.connect()
con.execute("""
  CREATE SECRET tradytics (
    TYPE S3,
    KEY_ID 'YOUR_API_KEY',
    SECRET 'YOUR_API_KEY',
    ENDPOINT 'files.tradytics.com',
    URL_STYLE 'path',
    REGION 'us-east-1'
  );
""")
df = con.sql("""
  SELECT date, count(*) AS prints, sum(premium_usd) AS notional
  FROM read_parquet('s3://flatfiles/options_flow_v1/2026/*/*.parquet')
  WHERE symbol = 'NVDA'
  GROUP BY date
  ORDER BY date DESC
  LIMIT 10
""").df()
print(df)
```

```bash
AWS_ACCESS_KEY_ID=YOUR_API_KEY AWS_SECRET_ACCESS_KEY=YOUR_API_KEY \
  aws s3 sync s3://flatfiles/options_flow_v1/2026/ ./data/options_flow/ \
  --endpoint-url https://files.tradytics.com
```

## REST API + presigned HTTPS downloads

Every file is sorted by symbol and timestamp inside 100K-row ZSTD Parquet row groups and served directly from edge object storage with full HTTP Range support. Use the REST endpoints below to inspect manifests, checksums, and 15-minute presigned HTTPS URLs.

```python
import duckdb

url = "https://tradytics.com/api/public/v1/files/options_flow_v1/2026-12-09.parquet?apiKey=YOUR_KEY"
df = duckdb.sql(f"SELECT time, contract, side, premium_usd, iv, delta FROM read_parquet('{url}') WHERE symbol = 'NVDA'").df()
print(df.head())
```

## Plan access

- Free: latest completed file of each dataset as a schema sample.
- Plus: rolling last 30 days on daily datasets (plus recent monthly and quarterly partitions).
- Pro, Business, Scale, Enterprise, and x402: full multi-year historical archive across all derived datasets.

## List flat-file datasets

`GET /files` (scope `market`)

List all available ZSTD Parquet datasets with their cadence, column schema, sort order, file count, total size, and date coverage.

| Field | Type | Description |
| --- | --- | --- |
| `id, title, description, category` | string | Dataset identifier (e.g. `options_flow_v1`), display title, summary, and dataset category. |
| `scope` | string | Required API key scope to list or download files from this dataset (`options`, `darkpool`, `perps`, `probabilities`, `research`, `signals`, or `fund`). |
| `cadence` | string | Partition cadence: `daily` (`YYYY-MM-DD`), `monthly` (`YYYY-MM`), or `quarterly` (`YYYY-Q1`..`YYYY-Q4`). |
| `format, compression` | string | File format (`parquet`) and compression codec (`zstd`). |
| `sort_by, columns` | array | Row-group sort keys and column names inside every Parquet file. |
| `file_count, total_rows, total_bytes` | integer | Published file count, cumulative row count, and compressed byte total. |
| `earliest, latest` | string | null | First and latest published partition keys, or null if none yet. |
| `updated_at` | string | null | Timestamp of the most recent published file in ISO 8601 UTC. |

Request: `GET https://tradytics.com/api/public/v1/files?apiKey=YOUR_API_KEY`

## List dataset files

`GET /files/{dataset}` (scope `options`, cursor-paged)

List published Parquet partitions for one dataset, newest first, with row counts, compressed byte sizes, SHA-256 checksums, and direct download URLs.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `dataset` | path | string | Dataset id from `GET /files`, e.g. `options_flow_v1`, `darkpool_flow_v1`, `dealer_exposure_v1`, or `sec_13f_v1`. Required. |
| `from` | query | string | Start partition inclusive (`YYYY-MM-DD`, `YYYY-MM`, or `YYYY-Q1`). |
| `to` | query | string | End partition inclusive (`YYYY-MM-DD`, `YYYY-MM`, or `YYYY-Q3`). |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `partition` | string | Partition key (`YYYY-MM-DD`, `YYYY-MM`, or `YYYY-Q1`..`YYYY-Q4`). |
| `filename, path` | string | Suggested local filename and canonical object storage key. |
| `rows, size_bytes` | integer | Exact row count and ZSTD-compressed file size in bytes. |
| `sha256` | string | Lowercase hex SHA-256 checksum of the Parquet file. |
| `published_at` | string | UTC publication timestamp (ISO 8601). |
| `download_url` | string | API redirect URL (append `&apiKey=<key>` to stream directly via 302 redirect). |

Request: `GET https://tradytics.com/api/public/v1/files/options_flow_v1?limit=5&apiKey=YOUR_API_KEY`

## Get Parquet download URL

`GET /files/{dataset}/{partition}` (scope `options`)

Return a short-lived 15-minute presigned HTTPS URL and file metadata for one Parquet partition. Pass `download=true` (or append `.parquet` to the partition) to receive a `302` redirect straight to the file.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `dataset` | path | string | Dataset id from `GET /files`, e.g. `options_flow_v1`. Required. |
| `partition` | path | string | Partition key (`2026-12-09`, `2026-12`, or `2026-Q3`), optionally suffixed with `.parquet` for a direct 302 redirect. Required. |
| `download` | query | boolean | When `true`, reply with a `302` redirect directly to the presigned Parquet URL instead of JSON. Default `false`. |

| Field | Type | Description |
| --- | --- | --- |
| `dataset, partition, filename, path` | string | Dataset id, partition key, download filename, and object key. |
| `rows, size_bytes, expires_in` | integer | Row count, compressed file size in bytes, and URL lifetime in seconds (`900`). |
| `sha256, format, compression` | string | SHA-256 hex digest, `parquet`, and `zstd`. |
| `published_at` | string | UTC publication timestamp (ISO 8601). |
| `url` | string | Short-lived read-only presigned HTTPS URL supporting HTTP Range requests. |

Request: `GET https://tradytics.com/api/public/v1/files/options_flow_v1/2026-12-09?apiKey=YOUR_API_KEY`
