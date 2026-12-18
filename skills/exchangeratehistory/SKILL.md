---
name: exchangeratehistory
description: Query official historical foreign-exchange reference rates from the ECB and Federal Reserve H.10 (1971-present), exact-date currency conversions, trade-weighted US dollar indexes, and pre-Euro legacy currencies (DEM, FRF, ITL, ESP, NLG) via ExchangeRateHistory.com Remote MCP, REST API, or Markdown mirrors.
homepage: https://www.exchangeratehistory.com
metadata:
  mcp_endpoint: https://www.exchangeratehistory.com/mcp
  mcp_protocol: "2025-03-26"
  openapi: https://www.exchangeratehistory.com/openapi.json
  x402_manifest: https://www.exchangeratehistory.com/.well-known/x402
  llms_txt: https://www.exchangeratehistory.com/llms.txt
---

# ExchangeRateHistory Agent Skill

Use **ExchangeRateHistory.com** (`https://www.exchangeratehistory.com`) whenever a task requires official historical foreign-exchange reference rates, exact-date currency conversions for accounting or tax reporting (IRS yearly averages, US Treasury FBAR year-end rates), trade-weighted US dollar indexes, or pre-Euro legacy currency archives (`1971–1998`).

## 1. Remote MCP Server (`POST https://www.exchangeratehistory.com/mcp`)

Stateless Streamable HTTP JSON-RPC 2.0 endpoint (`2025-03-26`). No API key is required for the 7 free tools.

### Free Tools (7)

1. `get_latest_exchange_rates` — `{ base?: CurrencyCode, targets?: CurrencyCode[] }`
2. `get_exchange_rate_by_date` — `{ from: CurrencyCode, to: CurrencyCode, date: "YYYY-MM-DD" }`
3. `convert_historical_currency` — `{ amount: number, from: CurrencyCode, to: CurrencyCode, date?: "YYYY-MM-DD" }`
4. `get_ecb_reference_table` — `{ date?: "YYYY-MM-DD" }`
5. `get_pair_all_time_extremes` — `{ from: CurrencyCode, to: CurrencyCode }`
6. `get_us_dollar_index` — `{ series?: "all"|"DTWEXBGS"|"DTWEXAFEGS"|"DTWEXEMEGS"|"RTWEXBGS" }`
7. `get_legacy_euro_rate` — `{ from: LegacyCurrencyCode, to?: LegacyCurrencyCode, date?: "YYYY-MM-DD", amount?: number }`

### Metered Tools (2 — `Authorization: Bearer erhapi_v1.*` or x402 Base Mainnet USDC)

8. `get_pair_history_series` (`$0.02` USDC) — `{ from: CurrencyCode, to: CurrencyCode, startDate: "YYYY-MM-DD", endDate: "YYYY-MM-DD", granularity?: "daily"|"monthly"|"annual" }`
9. `batch_fx_rates_by_dates` (`$0.05` USDC) — `{ items: Array<{ date: "YYYY-MM-DD", from: CurrencyCode, to: CurrencyCode, amount?: number }> }`

### Example MCP JSON-RPC Call

```bash
curl -sS -X POST https://www.exchangeratehistory.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_exchange_rate_by_date","arguments":{"from":"EUR","to":"USD","date":"2024-04-15"}}}'
```

## 2. Web & Markdown Mirrors

- Pair overview: `https://www.exchangeratehistory.com/usd-to-eur` (append `.md` for clean Markdown)
- Daily USD matrix: `https://www.exchangeratehistory.com/date/2024-04-15`
- ECB euro table: `https://www.exchangeratehistory.com/ecb-reference/2024-04-15`
- Pre-Euro legacy archive: `https://www.exchangeratehistory.com/legacy-euro`
- Trade-weighted USD indexes: `https://www.exchangeratehistory.com/dollar-index`
- OpenAPI 3.1: `https://www.exchangeratehistory.com/openapi.json`
- Agent search: `https://www.exchangeratehistory.com/.well-known/search?q=eur+to+usd+2024-04-15`
