# ExchangeRateHistory.com — Public MCP Server, Agent Skill & Historical FX Reference

[![Canonical Site](https://img.shields.io/badge/web-exchangeratehistory.com-0b4f6c)](https://www.exchangeratehistory.com)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-0f766e)](https://www.exchangeratehistory.com/mcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

Independent historical foreign-exchange and official reference-rate archive covering **33 major currencies (`1971–present`)**, **ECB euro reference tables (`1999–present`)**, **Federal Reserve H.10 noon buying rates**, **IRS yearly average & US Treasury FBAR year-end tax-reporting rates**, **trade-weighted US dollar indexes**, and **pre-Euro legacy currencies (`DEM`, `FRF`, `ITL`, `ESP`, `NLG`, `1971–1998`)**.

---

## Remote MCP Server (Streamable HTTP, Zero Install)

- **Endpoint:** `POST https://www.exchangeratehistory.com/mcp`
- **Protocol:** `2025-03-26` (Streamable HTTP, JSON-RPC 2.0)
- **Authentication:** None required for the 7 free tools (`Authorization: Bearer erhapi_v1.*` or x402 Base Mainnet USDC for the 2 metered batch/history tools)
- **Server Card:** `https://www.exchangeratehistory.com/.well-known/mcp/server-card.json`

### MCP Client Configuration

```json
{
  "mcpServers": {
    "exchangeratehistory": {
      "url": "https://www.exchangeratehistory.com/mcp"
    }
  }
}
```

### Available Tools (9)

| Tool | Tier | Description |
| :--- | :---: | :--- |
| `get_latest_exchange_rates` | Free | Latest official cross rates for up to 33 currencies against a base |
| `get_exchange_rate_by_date` | Free | Official reference rate for one pair on a date (with holiday carry-back provenance) |
| `convert_historical_currency` | Free | Convert an amount at the official reference rate for a date |
| `get_ecb_reference_table` | Free | EUR-base ECB reference table for a date (`1999-01-04` onward) |
| `get_pair_all_time_extremes` | Free | All-time high and low fixings for a curated currency pair |
| `get_us_dollar_index` | Free | Fed H.10 trade-weighted US dollar indexes (`DTWEXBGS`, `DTWEXAFEGS`, `DTWEXEMEGS`, `RTWEXBGS`) |
| `get_legacy_euro_rate` | Free | Pre-Euro `1971–1998` legacy currency rates (`DEM`, `FRF`, `ITL`, `ESP`, `NLG`) |
| `get_pair_history_series` | Metered | Daily, monthly, or annual historical series |
| `batch_fx_rates_by_dates` | Metered | Up to 250 historical currency-pair lookups or conversions in one call |

---

## Install as an Agent Skill

```bash
npx skills add ticklayer/exchangeratehistory
```

---

## Additional Machine Interfaces

- **OpenAPI 3.1:** `https://www.exchangeratehistory.com/openapi.json`
- **Commercial API & x402 Discovery:** `https://www.exchangeratehistory.com/.well-known/x402`
- **llms.txt / llms-full.txt:** `https://www.exchangeratehistory.com/llms.txt`
- **Markdown Mirrors:** Append `.md` to any public page (e.g. `/usd-to-eur.md`, `/annual/2026.md`)

---

## Disclaimer

ExchangeRateHistory.com is an independent historical foreign-exchange and official reference-rate archive. Published exchange rates, currency conversions, and tax-period averages are provided for informational, accounting-reference, and research purposes only and do not constitute tax, legal, accounting, or investment advice. Displayed benchmarks reflect official central-bank and government reference releases (ECB, Federal Reserve H.10, US Treasury, and IRS) and exclude retail bank wire spreads, card network markups, and transfer fees.
