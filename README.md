# SEO Toolkit Europe MCP server

Remote MCP server of seotoolkit.eu, a site about SEO in Europe: referring domains of any website from the Common Crawl domain graph with its strongest linking sites, a live on-page SEO check of one URL in 12 checks, the plans of nine SEO suites in EUR, PLN or SEK with German, Dutch, Polish or Swedish VAT and their change history, and typical SEO audit costs in Poland. Read-only, no account, answers in English, German, Dutch, Polish and Swedish.

- **Website:** [seotoolkit.eu](https://seotoolkit.eu)
- **Documentation:** [seotoolkit.eu/en/ai-assistants](https://seotoolkit.eu/en/ai-assistants/)
- **Endpoint:** `https://seotoolkit.eu/mcp?src=mcp` (MCP Streamable HTTP, public, no authentication, no API key)

## Tools

- `lookup_backlinks`: Returns the number of referring domains from the Common Crawl domain graph (seotoolkit.eu's own data), the domain's rank among all domains with the same ending that...
- `check_page_seo`: Fetches the public URL live and checks HTTP status and redirects, HTTPS, title, meta description, H1, canonical, noindex, robots.txt, lang, hreflang, structured data...
- `compare_seo_tool_plans`: Returns the vendors' list plans of nine SEO suites (or one, see tool), converted at ECB reference rates into the local currency, with the country's VAT for private...
- `estimate_seo_audit_cost`: Returns the typical cost range in PLN net for a company website, an online shop or a traffic drop after a migration, done yourself with a tool, by a freelancer or by...

All tools are read-only and stateless. Tool inputs are not stored or logged; see the privacy page.

## Connect

Any MCP client that supports remote servers:

```json
{
  "mcpServers": {
    "seo-toolkit-europe": {
      "type": "http",
      "url": "https://seotoolkit.eu/mcp?src=mcp"
    }
  }
}
```

Quick test:

```bash
curl -s -X POST 'https://seotoolkit.eu/mcp?src=mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

This repository holds the listing metadata only. The server itself is a hosted service run by the SEO Toolkit Europe website (https://seotoolkit.eu); see [privacy](https://seotoolkit.eu/en/privacy/) and [terms](https://seotoolkit.eu/en/terms/).
