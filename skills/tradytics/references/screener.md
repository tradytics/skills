# Screener

Filter US stocks and funds across price, technicals, fundamentals, [options flow, dark pool](https://tradytics.com/learn/stock-scanner-api), events and curated scan labels, rebuilt after each close.

## Screen stocks

`GET /screener/stocks` (scope `scanner`, cursor-paged)

The [stock screener](https://tradytics.com/learn/stock-scanner-api) filters any numeric field with `min_<field>` and `max_<field>` (`min_relative_volume=2&max_rsi=30`). Technicals, fundamentals, options flow, dark pool metrics and labels all come from the latest completed scan.

| Param | In | Type | Description |
| --- | --- | --- | --- |
| `min_<field>` | query | number | Minimum bound on any numeric screener field (e.g. `min_relative_volume=2`). |
| `max_<field>` | query | number | Maximum bound on any numeric screener field (e.g. `max_rsi=30`). |
| `labels` | query | string | Comma-separated label ids; a row must carry all of them. |
| `sector` | query | string | One sector, e.g. `Technology` or `Financial Services`. |
| `kind` | query | string | `stock`, `etf` or `adr`. |
| `symbol` | query | string | Comma-separated tickers, up to 100: just these rows, unfiltered. |
| `fields` | query | string | Comma-separated fields to return, or `all`. Default `symbol`, `name`, `kind`, `sector`, `date`, `price`, `change_pct`, `volume`, `relative_volume`, `market_cap_usd`, `rsi`, `technical_rating`, `options_premium_usd`, `options_net_premium_usd`, `implied_volatility_pct`, `dark_pool_value_usd`, `labels`. |
| `sort` | query | string | Field to sort by. Default `average_dollar_volume_usd`. |
| `order` | query | string | `asc` or `desc`. Default `desc`. |
| `limit` | query | integer | Rows per page, up to 1000. Default `100`. |
| `cursor` | query | string | `next_cursor` from the previous page. |

| Field | Type | Description |
| --- | --- | --- |
| `symbol` | string | Stock or ETF ticker symbol. |
| `name` | string | Company or fund short name. |
| `kind` | string | Security classification (`stock`, `etf`, or `adr`). |
| `sector` | string | Company sector classification; null for funds. |
| `industry` | string | Company industry classification; null for funds. |
| `date` | string | The session of the completed scan. Returned with price, change, gap or dollar volume. |
| `price` | number | Scan price in USD. |
| `change` | number | Price change in USD recorded by the scan. |
| `change_pct` | number | Percentage price change recorded by the scan. |
| `gap_pct` | number | Opening gap percentage recorded by the scan. |
| `after_hours_change_pct` | number | After-hours percentage move recorded by the scan. |
| `open` | number | Session opening price in USD. |
| `high` | number | Session high price in USD. |
| `low` | number | Session low price in USD. |
| `return_1w_pct` | number | Trailing 1-week return percentage. |
| `return_1m_pct` | number | Trailing 1-month return percentage. |
| `return_3m_pct` | number | Trailing 3-month return percentage. |
| `return_6m_pct` | number | Trailing 6-month return percentage. |
| `return_ytd_pct` | number | Year-to-date return percentage. |
| `return_1y_pct` | number | Trailing 1-year return percentage. |
| `from_52w_high_pct` | number | Percentage distance from the 52-week high. |
| `from_52w_low_pct` | number | Percentage distance from the 52-week low. |
| `dollar_volume_usd` | number | Scan price times scan volume in USD. |
| `volume` | integer | Session share volume. |
| `average_volume` | number | 20-session average daily share volume. |
| `average_dollar_volume_usd` | number | 20-session average daily dollar volume in USD. |
| `relative_volume` | number | Session volume divided by 20-session average volume. |
| `volume_date` | string | The session used for volume, dollar volume and relative volume. Returned with any of these fields. |
| `meta.volume_basis` | string | `last_completed_scan`. |
| `meta.quote_as_of` | string | Null because this endpoint reads the completed scan. |
| `average_true_range` | number | Average True Range (ATR) in USD. |
| `average_true_range_pct` | number | Average True Range as a percentage of price. |
| `average_daily_range_pct` | number | Average daily high-low range percentage. |
| `beta` | number | Historical beta versus the market. |
| `rsi` | number | 14-period Relative Strength Index (RSI). |
| `stochastic` | number | Stochastic %K oscillator reading. |
| `adx` | number | 14-period Average Directional Index (ADX). |
| `macd_histogram_pct` | number | MACD histogram as a percent of price. |
| `vs_sma_20_pct` | number | Percentage distance of price from the 20-day simple moving average. |
| `vs_sma_50_pct` | number | Percentage distance of price from the 50-day simple moving average. |
| `vs_sma_200_pct` | number | Percentage distance of price from the 200-day simple moving average. |
| `bollinger_width_pct` | number | Bollinger band width percentage. |
| `relative_strength` | integer | The year's return weighted to its last quarter, ranked across the market, 1 to 99. |
| `technical_rating` | number | -1 (strong sell) to 1 (strong buy). |
| `closes_30d` | array | The last 30 closes scaled 0 to 99 within their range. |
| `market_cap_usd` | integer | Market capitalization in USD. |
| `pe_ratio` | number | Trailing price-to-earnings ratio. |
| `peg_ratio` | number | Price/earnings-to-growth ratio. |
| `price_to_sales` | number | Trailing price-to-sales ratio. |
| `price_to_book` | number | Price-to-book ratio. |
| `price_to_free_cash_flow` | number | Price-to-free-cash-flow ratio. |
| `ev_to_ebitda` | number | Enterprise value to trailing EBITDA ratio. |
| `free_cash_flow_yield_pct` | number | Trailing free cash flow yield percentage. |
| `dividend_yield_pct` | number | Trailing dividend yield percentage. |
| `eps_ttm` | number | Trailing twelve-month EPS. |
| `gross_margin_pct` | number | Trailing gross margin percentage. |
| `operating_margin_pct` | number | Trailing operating margin percentage. |
| `net_margin_pct` | number | Trailing net profit margin percentage. |
| `return_on_equity_pct` | number | Trailing return on equity percentage. |
| `return_on_assets_pct` | number | Trailing return on assets percentage. |
| `return_on_invested_capital_pct` | number | Trailing return on invested capital percentage. |
| `debt_to_equity` | number | Total debt to stockholders' equity ratio. |
| `current_ratio` | number | Current assets over current liabilities. |
| `payout_ratio_pct` | number | Dividend payout ratio percentage. |
| `analyst_rating` | number | Average analyst rating from 1 (strong sell) to 5 (strong buy). |
| `analysts` | integer | Number of Wall Street analysts covering the stock. |
| `analyst_buy_pct` | number | Percentage of covering analysts rating the stock a buy. |
| `price_target` | number | Consensus average analyst price target in USD. |
| `upside_to_target_pct` | number | Percentage implied upside to the consensus price target. |
| `next_earnings_date` | string | Scheduled next earnings report date (`YYYY-MM-DD`). |
| `days_to_earnings` | integer | Calendar days until the next earnings report. |
| `last_surprise_pct` | number | Most recent quarterly EPS surprise percentage. |
| `days_since_earnings` | integer | Calendar days elapsed since the last earnings report. |
| `insider_net_usd` | number | Insider buys less sells over 30 days in USD. |
| `congress_net_trades` | integer | Congress buys less sells over 45 days. |
| `short_interest_pct` | number | Short interest as a percentage of shares outstanding. |
| `days_to_cover` | number | Short interest divided by average daily volume. |
| `short_volume_pct` | number | Short sale share of off-exchange session volume, percentage. |
| `options_premium_usd` | number | Total session options flow premium in USD. |
| `options_net_premium_usd` | number | Bullish minus bearish session options premium in USD. |
| `options_bullish_pct` | number | Bullish share of session options premium, percentage. |
| `put_call_premium_ratio` | number | Put premium over call premium. |
| `options_net_premium_5d_usd` | number | Cumulative net options premium over five sessions in USD. |
| `options_net_premium_5d_pct` | number | Five-session net premium as a percentage of five-session total premium. |
| `options_premium_relative` | number | Session options premium divided by 20-session average. |
| `sweep_premium_usd` | number | Session options premium executed via sweeps in USD. |
| `opening_premium_usd` | number | Session options premium from likely opening trades in USD. |
| `million_dollar_trades` | integer | Options flow prints of $1M or more. |
| `implied_volatility_pct` | number | 30-day implied volatility percentage. |
| `iv_rank` | number | 52-week implied volatility rank from 0 to 100. |
| `iv_change` | number | Implied volatility change in percentage points. |
| `implied_move_pct` | number | The daily move IV implies. |
| `dark_pool_value_usd` | number | Off-exchange block notional on `dark_pool_date` in USD. |
| `dark_pool_relative` | number | Session dark pool value divided by 20-session average. |
| `dark_pool_vs_5d_pct` | number | Session dark pool value percentage change versus 5-session average. |
| `dark_pool_average_5d_usd` | number | Five-session daily average dark pool dollar volume in USD. |
| `dark_pool_5d_usd` | number | Five-session cumulative dark pool dollar volume in USD. |
| `exchange_blocks_usd` | number | Lit-exchange block dollar volume in USD. |
| `closing_auction_usd` | number | Closing auction dollar volume in USD. |
| `opening_auction_usd` | number | Opening auction dollar volume in USD. |
| `dark_pool_ask_share_pct` | number | Ask-side share of classified dark pool prints over five sessions, percentage. |
| `off_exchange_share_pct` | number | Off-exchange share of total block dollar volume over five sessions, percentage. |
| `labels` | array | Label ids the row carries. |

## Screener fields

`GET /screener/fields` (scope `scanner`)

Every field with its group and type, and [every label](https://tradytics.com/learn/tradytics-scanner) with its group and lean.

| Field | Type | Description |
| --- | --- | --- |
| `fields[]` | array | `name`, `group` (Price, Technical, Options, Dark pool …), `type` (`number`, `string`, `date` or `array`). |
| `labels[]` | array | `id`, `name`, `group`, `lean` (1 bullish, -1 bearish, 0 neither). |
