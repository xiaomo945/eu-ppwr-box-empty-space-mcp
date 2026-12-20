# EU PPWR (2025/40) 50% Empty Space Void-Ratio & Box Fleet Optimizer (`flyinghippo/eu-ppwr-box-empty-space-mcp`)

[![Glama MCP Server](https://glama.ai/mcp/servers/xiaomo945/eu-ppwr-box-empty-space-mcp/badges/score.svg)](https://glama.ai/mcp/servers/xiaomo945/eu-ppwr-box-empty-space-mcp)

> 🔍 **Glama MCP Listing & Inspector**: Browse tool schemas, inspect quality checks, or test live via [Glama MCP Inspector](https://glama.ai/mcp/inspector) on [https://glama.ai/mcp/servers/xiaomo945/eu-ppwr-box-empty-space-mcp](https://glama.ai/mcp/servers/xiaomo945/eu-ppwr-box-empty-space-mcp).

This Apify Actor and Model Context Protocol (MCP) server helps ecommerce teams estimate empty space for rectangular cartons and compare alternative sizes in an existing carton fleet. The dimensional screen uses `(V_pack - V_prod) / V_pack`. Enter internal carton dimensions and packaged-product dimensions in consistent units.

Use the [free browser calculator](https://tryouraitools.com/tools/ppwr-void-fill-auditor/) to screen one carton before comparing a fleet. Review the estimate before ordering cartons, especially for irregular items or shipments that need protective space.

**PPWR timing.** Article 24(1) sets a 50% ceiling for empty space in grouped, transport and ecommerce packaging from the later of 1 January 2030 and three years after the implementing acts under Article 24(2) enter into force. The tool is a planning screen; actual measurement and eligible exceptions depend on the applicable rules. See the [regulation](https://eur-lex.europa.eu/eli/reg/2025/40/oj/eng) and [Commission guidance](https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX%3A52026XC03084).

- **Free Zero-Upload Browser Tools**: [EU PPWR Void-Fill Box Auditor](https://tryouraitools.com/tools/ppwr-void-fill-auditor/) · [FBA 60-Day Reimbursement Auditor](https://tryouraitools.com/tools/fba-reimbursement-auditor/) · [Compliance Hub](https://tryouraitools.com/kit/)
- **Browser calculator upgrade:** The calculator page lists the optional **PPWR24 Guard Pro (VF1)** at $59 one-time. Use that page for the feature list and checkout.
- **Offline downloads:** The [FBA reimbursement and PPWR box audit kit ($59)](https://9062378722276.gumroad.com/l/2027-fba-60day-reimbursement-eu-ppwr-kit) is a separate Gumroad ZIP. The [GPSR and PPWR seller reference pack ($19)](https://9062378722276.gumroad.com/l/eu-gpsr-ppwr-compliance-pack) contains multilingual CSV tables and listing snippets.

## Quick Install in Claude Code / Claude Desktop / Cursor (`mcp.json`)

```json
{
  "mcpServers": {
    "eu-ppwr-box-empty-space-mcp": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.apify.com/?actors=flyinghippo/eu-ppwr-box-empty-space-mcp"]
    }
  }
}
```

Or run locally via stdio without cloud dependencies:

```bash
node src/main.mjs --mcp-stdio
```

## Pay-Per-Event Pricing & MCP Tools

| Tool / PPE Event | Price (USD) | Deterministic 3D Geometry Check |
|---|---|---|
| `actor-start` | `$0.0005` | Actor startup / MCP initialization |
| `ppwr-void-ratio-audit` | `$0.003` | Computes void percentage per SKU, catches Art. 24 void-fill classification mistakes, and flags estimates over the 50% screening threshold |
| `box-fleet-optimizer` | `$0.005` | Matches SKUs across 6 orthogonal rotations against your carton catalog to cut wasted air volume and freight dimensional weight |

## Offline Compliance Kits & Notice

- Compare available tools and confirm the exact product scope before checkout.
- This dimensional estimate supports carton selection. Confirm tool outputs against the applicable Article 24 methodology before using them as compliance evidence.

## Local Verification

```bash
npm test
```
