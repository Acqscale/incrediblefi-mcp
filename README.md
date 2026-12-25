# IncredibleFi MCP Server (`com.incrediblefi/loan-marketplace`)

[![IncredibleFi MCP connector](https://glama.ai/mcp/connectors/com.incrediblefi/loan-marketplace/badges/score.svg)](https://glama.ai/mcp/connectors/com.incrediblefi/loan-marketplace)

> **IncredibleFi connects you with loan options and is not a lender.**

Official documentation and client configurations for IncredibleFi's hosted **Model Context Protocol (MCP)** server (**Streamable HTTP**). Query published lender facts, 50-state statutory rate caps, official `.gov` regulator links, lower-cost borrowing alternatives, household economic data, and illustrative loan payment calculations in **English (`en`)** and **Spanish (`es`)** with zero authentication required for read-only tools.

## Endpoints & Discovery

- **Primary MCP Endpoint (`Streamable HTTP`):** `https://www.incrediblefi.com/mcp`
- **Research & Household Economy MCP:** `https://www.incrediblefi.com/research/mcp`
- **Discovery Manifest:** [`https://www.incrediblefi.com/.well-known/mcp.json`](https://www.incrediblefi.com/.well-known/mcp.json)
- **LLM Documentation:** [`https://www.incrediblefi.com/llms.txt`](https://www.incrediblefi.com/llms.txt) · [`llms-full.txt`](https://www.incrediblefi.com/llms-full.txt)

## Coverage

- **204 verified lenders** across 14 active categories (bilingual English & Spanish disclosures, licensing snapshots, and FDIC partner bank mappings)
- **50-state + DC lending rules** with statutory APR/interest-rate caps, licensing frameworks, borrower protections, and official `.gov` regulator lookup links
- **37 bilingual audio guides** and money management resources paired with interactive calculators
- **Stateless JSON-RPC over Streamable HTTP** — read-only informational tools require no API key or OAuth setup

## Available Read-Only Tools

| Tool | Description |
|---|---|
| `lookup_lender` | Look up published lender directory facts by name or URL slug (`en` / `es`). |
| `list_lenders_by_kind` | List lenders alphabetically by category with optional 2-letter US state filter (`en` / `es`). |
| `compare_lenders` | Side-by-side comparison of 2 to 4 lenders from published disclosures (`en` / `es`). |
| `check_lender_licensing` | FDIC/NCUA snapshots, underlying bank entities, state coverage, and regulator check steps. |
| `find_lender_alternatives` | Published lower-cost alternatives (credit unions, CDFIs, capped-APR lenders) for a lender or advance app. |
| `get_state_loan_rules` | Published state personal loan statutory rate caps, regulator links, and borrower protections (`en` / `es`). |
| `find_state_alternatives` | Lower-cost borrowing alternatives filtered by US state and statutory rate limits. |
| `estimate_loan_payment` | Illustrative monthly payment, net cash after origination fee, total interest, and total cost calculator. |
| `get_borrowing_demand` | Published Borrowing Demand Index aggregate metrics and stated borrowing reasons. |
| `get_county_economy` | Published County Atlas and household economic metrics by state/county. |
| `get_loan_application_fields` | Open schema of form fields, allowed values, and validation rules for `incrediblefi.com`. |

- **Resource:** `incrediblefi://about` — overview of IncredibleFi and non-lender disclosures.

## Client Configurations

### Claude Desktop

Add a remote connector in **Claude Desktop → Settings → Connectors** using:

- **URL:** `https://www.incrediblefi.com/mcp`

Or configure via `mcp-remote` in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "incrediblefi": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.incrediblefi.com/mcp"]
    }
  }
}
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in your project):

```json
{
  "mcpServers": {
    "incrediblefi": {
      "url": "https://www.incrediblefi.com/mcp"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json` (or user MCP settings):

```json
{
  "servers": {
    "incrediblefi": {
      "type": "http",
      "url": "https://www.incrediblefi.com/mcp"
    }
  }
}
```

### ChatGPT Remote MCP

In **ChatGPT → Settings → Connectors / Developer Mode**, add a new Remote MCP Server:

- **Name:** `IncredibleFi`
- **MCP Server URL:** `https://www.incrediblefi.com/mcp`
- **Authentication:** None (read-only informational tools are open without OAuth)

## Glama Listing & Online Testing

Browse tool definitions, view the Glama quality score, and test the server online using [MCP Inspector](https://glama.ai/mcp/inspector) on the [IncredibleFi Glama Connector Listing](https://glama.ai/mcp/connectors/com.incrediblefi/loan-marketplace).

## Disclosure

IncredibleFi is operated by **Acqscale Inc.** ([www.incrediblefi.com](https://www.incrediblefi.com)). IncredibleFi connects you with loan options and is not a lender. Each lender sets its own rates, fees, and terms, and lenders may check your credit. All directory facts, state statutory rules, and payment calculations returned by the MCP server are informational only.

## License

This documentation and configuration repository is licensed under the [MIT License](./LICENSE) — Copyright © 2026 Acqscale Inc.
