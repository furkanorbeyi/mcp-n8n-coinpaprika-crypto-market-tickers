# CoinPaprika Live Crypto Market Tickers & Movers API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://api.coinpaprika.com/v1/tickers?limit=50` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/coinpaprika-crypto-market-tickers
- **Apify Actor ID:** `furkan_orbeyi/coinpaprika-crypto-market-tickers`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-coinpaprika-crypto-market-tickers": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/coinpaprika-crypto-market-tickers"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "id": "btc-bitcoin",
  "name": "Bitcoin",
  "symbol": "BTC",
  "rank": 1,
  "total_supply": 20120325,
  "max_supply": 21000000,
  "beta_value": 1.06517,
  "first_data_at": "2010-07-17T00:00:00Z",
  "last_updated": "2026-12-02T18:37:06Z",
  "quotes": {
    "USD": {
      "price": 59343.912122474576,
      "volume_24h": 16201569611.82019,
      "volume_24h_change_24h": -27.489999771118164,
      "market_cap": 1194018264580,
      "market_cap_change_24h": -2.2100000381469727,
      "percent_change_15m": -0.12999999523162842,
      "percent_change_30m": -0.15000000596046448,
      "percent_change_1h": -0.10999999940395355,
      "percent_change_6h": -1.0399999618530273,
      "percent_change_12h": -0.7799999713897705,
      "percent_change_24h": -2.2200000286102295,
      "percent_change_7d": -1.2100000381469727,
      "percent_change_30d": -23.270000457763672,
      "percent_change_1y": -36.0099983215332,
      "ath_price": 126173.1777846797,
      "ath_date": "2025-10-06T19:00:40Z",
      "percent_from_price_ath": -52.99
    }
  },
  "_sourceUrl": "https://api.coinpaprika.com/v1/tickers?limit=50",
  "_extractedAt": "2026-12-02T18:39:44.725Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~coinpaprika-crypto-market-tickers/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
