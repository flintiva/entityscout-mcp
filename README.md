# EntityScout MCP Server (`com.flintiva/entityscout`)

[![Apify Store](https://img.shields.io/badge/Apify%20Store-EntityScout-00A88F?style=flat-square)](https://apify.com/flintiva/secretary-of-state-business-search)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.flintiva%2Fentityscout-2563EB?style=flat-square)](https://registry.modelcontextprotocol.io/v0/servers?search=com.flintiva/entityscout)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP%20MCP-0F172A?style=flat-square)](https://flintiva--secretary-of-state-business-search.apify.actor/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-64748B?style=flat-square)](./LICENSE)

**Remote Streamable HTTP MCP server for US Secretary of State business search, UK Companies House verification, GLEIF corporate parent trees, reverse officer and registered-agent networks, UCC liens, US Treasury OFAC SDN screening, and daily newly registered LLCs and SEC Form D funded startups.**

Connect Claude Desktop, Claude Code, Cursor, VS Code, OpenAI Agents SDK, or n8n directly to **13.6M+ verified official business records** with zero local installation, zero headless browsers, and `$0.00` pre-flight pool counts.

- **Remote MCP Endpoint:** `https://flintiva--secretary-of-state-business-search.apify.actor/mcp`
- **Apify Store Actor:** [flintiva/secretary-of-state-business-search](https://apify.com/flintiva/secretary-of-state-business-search)
- **Authentication:** `Authorization: Bearer <APIFY_TOKEN>` ([get a free Apify token](https://console.apify.com/settings/integrations))

## What You Can Query From Any AI Agent

- **KYB Entity Verification (`entity_search`):** Look up US corporations and LLCs across all 50 states, UK Companies House (`GB`) with live director hydration, and 200+ global jurisdictions via GLEIF LEI parent trees, SEC EDGAR CIKs, active UCC liens, and built-in `<5ms` OFAC SDN screening (`$0.00` extra).
- **Daily New Business & Funded Startup Leads (`new_filings`):** Pull newly registered LLCs and corporations across Florida, New York, Texas, Connecticut, Colorado, Oregon, Washington, Pennsylvania, and the UK, plus newly licensed local metro businesses and SEC Form D operating startups (`excludeInvestmentFunds: true`) with optional geo-proved website and DNS MX/DMARC email enrichment.
- **Reverse Officer, Registered Agent & Address Networks (`officer_network`):** Map all companies sharing an executive officer, director, registered agent, or street address / suite number to uncover shell clusters and beneficial ownership links.
- **Zero-Cost Pre-Flight Estimates (`preview_entity_count`):** Check exact matching counts grouped by jurisdiction, entity category, and industry plus 3 sample company names at `$0.00` before pulling paid records.

## Available MCP Tools

| Tool Name | Purpose | Billing | Key Parameters |
| :--- | :--- | :--- | :--- |
| `search_business_entities` | KYB name/ID lookup, reverse officer/agent/address network search, UCC liens & OFAC SDN screening | `$0.0042` per delivered entity (`+$0.0015` only if `enrichCompanyContacts: true` attaches a verified contact; `$0.00` on 0 matches) | `companyNames`, `registrationNumbers`, `officerOrAgentName`, `streetAddressQuery`, `jurisdictions`, `countries`, `matchMode`, `includeUccLiens`, `screenOfacSanctions`, `enrichCompanyContacts`, `outputMode`, `maxResults` |
| `discover_new_business_filings` | Chronological feed of newly formed LLCs, corporations, UK incorporations, municipal licenses, and SEC Form D funded startups | `$0.0042` per delivered entity (`+$0.0015` optional verified contact enrichment; `$0.00` on skipped `onlyNewEntities` duplicates) | `jurisdictions`, `cities`, `postalCodePrefixes`, `timeRange`, `entityCategories`, `signalTypes`, `industries`, `minFundingAmountUsd`, `excludeInvestmentFunds`, `enrichCompanyContacts`, `onlyNewEntities`, `watchId`, `maxResults` |
| `preview_entity_count` | Instant matching pool breakdown by jurisdiction, entity type, and industry plus 3 sample names | **`$0.00` (always free)** | `companyNames`, `officerOrAgentName`, `streetAddressQuery`, `jurisdictions`, `countries`, `cities`, `timeRange`, `entityCategories`, `signalTypes`, `industries`, `minFundingAmountUsd`, `excludeInvestmentFunds` |

## Client Setup Guides

Replace `<APIFY_TOKEN>` with your personal API token from [Apify Console Integrations](https://console.apify.com/settings/integrations).

### 1. Claude Code (CLI)

```bash
claude mcp add --transport http entityscout \
  https://flintiva--secretary-of-state-business-search.apify.actor/mcp \
  --header "Authorization: Bearer <APIFY_TOKEN>"
```

### 2. Claude Desktop (`claude_desktop_config.json`)

Use `mcp-remote` to bridge Claude Desktop to the remote Streamable HTTP MCP endpoint:

```json
{
  "mcpServers": {
    "entityscout": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://flintiva--secretary-of-state-business-search.apify.actor/mcp",
        "--header",
        "Authorization: Bearer ${APIFY_TOKEN}"
      ],
      "env": {
        "APIFY_TOKEN": "<APIFY_TOKEN>"
      }
    }
  }
}
```

### 3. Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "entityscout": {
      "url": "https://flintiva--secretary-of-state-business-search.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

### 4. VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "entityscout": {
      "type": "http",
      "url": "https://flintiva--secretary-of-state-business-search.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${input:apify_token}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "apify_token",
      "description": "Apify API Token",
      "password": true
    }
  ]
}
```

### 5. OpenAI Agents SDK (Python)

```python
import os
from agents import Agent, Runner
from agents.mcp import MCPServerStreamableHttp

async def run():
    async with MCPServerStreamableHttp(
        name="EntityScout",
        params={
            "url": "https://flintiva--secretary-of-state-business-search.apify.actor/mcp",
            "headers": {"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
        },
    ) as server:
        agent = Agent(
            name="KYB Analyst",
            instructions="Verify companies, officers, UCC liens, and OFAC status using EntityScout.",
            mcp_servers=[server],
        )
        result = await Runner.run(agent, "Verify Stripe in Delaware and check its parent company and OFAC status.")
        print(result.final_output)
```

### 6. n8n (AI Agent MCP Client Tool)

1. Add an **MCP Client Tool** node connected to your AI Agent.
2. Set **Transport** to `HTTP Streamable`.
3. Set **Endpoint** to `https://flintiva--secretary-of-state-business-search.apify.actor/mcp`.
4. Set **Authentication** to **Header Auth** with Header Name `Authorization` and Value `Bearer <APIFY_TOKEN>`.

## Ready-to-Run Apify Store Presets

Run EntityScout in batch mode or schedule daily automated exports with flat CSV and Clay-ready tables:

- [EntityScout Main Actor (Apify Store)](https://apify.com/flintiva/secretary-of-state-business-search)
- [Florida Sunbiz New LLC Leads & Officers (Daily Feed)](https://apify.com/flintiva/secretary-of-state-business-search/examples/florida-sunbiz-new-llc-business-leads-daily)
- [US Secretary of State KYB Company & Officer Lookup](https://apify.com/flintiva/secretary-of-state-business-search/examples/us-secretary-of-state-kyb-business-verification)
- [Reverse Business Search by Address, Officer or Agent](https://apify.com/flintiva/secretary-of-state-business-search/examples/find-companies-by-registered-agent-or-address)
- [Company UCC Liens & OFAC Sanctions KYB Screening](https://apify.com/flintiva/secretary-of-state-business-search/examples/ucc-lien-and-ofac-sanctions-due-diligence-check)
- [New US LLCs & Local Businesses With Verified Emails](https://apify.com/flintiva/secretary-of-state-business-search/examples/newly-registered-us-businesses-with-verified-emails)
- [Newly Funded US Startups & Executives (SEC Form D)](https://apify.com/flintiva/secretary-of-state-business-search/examples/sec-form-d-newly-funded-startups-and-executives)
- [UK Companies House Directors, PSCs & New Companies](https://apify.com/flintiva/secretary-of-state-business-search/examples/uk-companies-house-directors-and-new-incorporations)
- [Delaware, California, Texas & NY Corporation Search](https://apify.com/flintiva/secretary-of-state-business-search/examples/delaware-california-texas-new-york-entity-lookup)

## More Remote MCP Servers by Flintiva

- **ShopRadar MCP** ([github.com/flintiva/shopradar-mcp](https://github.com/flintiva/shopradar-mcp)): Live-verified Shopify store leads across 3M+ domains with ad pixels, installed apps, AOV, and MX-verified emails.
- **HireScout MCP** ([github.com/flintiva/hirescout-mcp](https://github.com/flintiva/hirescout-mcp)): Search 2M+ jobs and 30K+ hiring companies across 50K+ employer career portals with verified contact emails and resume matching.

## Related B2B Data & MCP Tools by Flintiva

Combine all four live-verified Flintiva Actors and remote MCP servers for full-funnel prospecting, enrichment, and compliance:

* **[ShopRadar: Shopify Store Leads Scraper](https://apify.com/flintiva/shopify-store-leads-pixels):** Find live-verified Shopify stores across 3M+ domains by installed apps, 32 ad pixels (Meta, TikTok, Google, CTV), AOV, and MX-verified emails. Pair with StackRadar to cover non-Shopify e-commerce and B2B SaaS domains.
* **[HireScout: Career Site & ATS Jobs API](https://apify.com/flintiva/career-site-jobs-api):** Search 2M+ direct-employer open jobs and 30K+ hiring companies across 50K+ career sites (Workday, Greenhouse, Oracle, iCIMS, Ashby, Lever) with USD salaries, 190+ skills, and verified contacts. Pair with StackRadar to target fast-hiring teams missing your software category.
* **[EntityScout: Secretary of State Business Search](https://apify.com/flintiva/secretary-of-state-business-search):** Verify 13.6M+ US Secretary of State filings, UK Companies House, GLEIF LEI parent trees, SEC Form D startups, UCC liens, officers, and OFAC sanctions. Pair with ShopRadar or HireScout to verify legal entities and officers before enterprise outreach.
* **[StackRadar: Website Tech Stack Scraper](https://apify.com/flintiva/website-tech-stack-leads-scraper):** Discover B2B website leads across 1M+ ranked domains by tech stack and missing-tool whitespace, or scan URLs for 3K+ web & DNS SaaS tools, verified emails, phones, and DMARC health. Pair with EntityScout to enrich newly funded companies with live tech-stack signals.

## Support & License

- Support: `support@flintiva.com`
- License: [MIT](./LICENSE)
