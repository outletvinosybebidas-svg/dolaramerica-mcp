# Dólar América MCP server

[![Dólar América MCP connector](https://glama.ai/mcp/connectors/com.dolaramerica/dolar-latam/badges/score.svg)](https://glama.ai/mcp/connectors/com.dolaramerica/dolar-latam) [![mcptry](https://mcptry.com/badge/com.dolaramerica/dolar-latam)](https://mcptry.com/servers/com.dolaramerica/dolar-latam)

Remote [Model Context Protocol](https://modelcontextprotocol.io) server from [dolaramerica.com](https://dolaramerica.com) with open data for **16 Latin American countries**: live dollar rates (official, blue/parallel, MEP, CCL), daily history, probabilistic FX scenarios, and Argentina's live market panel (country risk, sovereign bonds, stocks, ADRs, CEDEARs, implied MEP/CCL), plus bitcoin in local currency, global markets and NYSE stocks with implied volatility.

- **Endpoint:** `https://dolaramerica.com/mcp`
- **Transport:** Streamable HTTP (protocol `2025-06-18`)
- **Authentication:** none. Free, no API key, no account.
- **Tools:** 16, all read-only (`readOnlyHint: true`)
- **Official MCP Registry:** [`com.dolaramerica/dolar-latam`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.dolaramerica)
- **Docs (es/pt):** https://dolaramerica.com/es/mcp/ · https://dolaramerica.com/pt/mcp/
- **Data license:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please cite *dolaramerica.com*.

> Information is for reference only and is not financial advice.

## Connect

### Claude (claude.ai / desktop)
Settings → Connectors → *Add custom connector* → URL `https://dolaramerica.com/mcp`.

### Claude Code
```bash
claude mcp add --transport http dolaramerica https://dolaramerica.com/mcp
```

### Cursor, Windsurf, VS Code and other clients
```json
{
  "mcpServers": {
    "dolaramerica": {
      "url": "https://dolaramerica.com/mcp"
    }
  }
}
```

### Clients that only speak stdio
```json
{
  "mcpServers": {
    "dolaramerica": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://dolaramerica.com/mcp"]
    }
  }
}
```

### Quick test with curl
```bash
curl -s https://dolaramerica.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_dolar","arguments":{"country":"argentina"}}}'
```

## Tools

| Tool | Title | Arguments (`?` = optional) |
|---|---|---|
| `list_countries` | Countries available (code, name, currency) | — |
| `get_dolar` | Today's dollar in a country, every rate type, buy/sell, source and time | `country` |
| `get_indice` | Latin American dollar index: official vs. parallel and the exchange gap | — |
| `convert` | Convert between USD/EUR and a local currency | `amount`, `country`, `from?`, `type?` |
| `get_historico` | Daily history of a rate (up to 365 days) | `country`, `type?`, `days?` |
| `get_escenarios` | Probabilistic dollar scenarios at 7/30/90 days (p10–p90) with backtest calibration | `country`, `horizon?` |
| `get_panel` | Live market panel (today: Argentina), refreshed every 5 min in market hours | `country?` |
| `get_riesgo_pais` | Argentina country risk (EMBI, bps) and daily series | `days?` |
| `get_bonos` | Most-traded Argentine sovereign bonds (US$ MEP and ARS prices) | — |
| `get_bolsa` | BYMA leading stocks, Argentine ADRs and market breadth | `country?`, `top?` |
| `get_mep_ccl` | Implied MEP and CCL computed instrument by instrument | — |
| `get_cedears` | Most-traded CEDEARs | `top?` |
| `get_crypto` | Bitcoin and ether in USD and local currency | `currency?` |
| `get_mercados_globales` | Global indices, DXY, US 10-year, commodities and LatAm currencies' daily move | — |
| `get_accion` | NYSE stock (incl. LatAm ADRs): price, volatility and 3-month scenario range | `ticker` |
| `get_volatilidad` | Options-implied vs. realized volatility of a US stock | `ticker` |

`country` accepts a slug or ISO code (`argentina`/`ar`, `mexico`/`mx`, `brasil`/`br`, `chile`/`cl`, `colombia`/`co`, `peru`/`pe`, `uruguay`/`uy`…). Call `list_countries` for the full list.

## Example prompts

- *¿A cuánto está hoy el dólar blue y el MEP en Argentina, y cuánta es la brecha con el oficial?*
- *How is the Argentine market doing today? Give me country risk, the AL30/GD30 bonds and the top movers.*
- *What range could the Mexican peso trade in over the next 30 days, and how much is 500 USD in pesos today?*
- *Quanto está o dólar hoje no Brasil e qual foi a variação no último mês?*

## Data sources

The server reads only dolaramerica.com's own database, which is filled by scheduled collectors from public sources: DolarApi, ArgentinaDatos, data912, Yahoo Finance and official exchange-rate feeds. Every response includes its source and timestamp. The MCP server itself makes no calls to third-party APIs on the user's behalf.

## Privacy

No accounts, no API keys, no personal data. Conversations are not stored; request logs are kept only for operations. Full policy: https://dolaramerica.com/es/privacidad/

## Support

contacto@dolaramerica.com · https://dolaramerica.com/es/mcp/

This repository holds the public documentation and the registry metadata ([`server.json`](server.json)) of the hosted server.
