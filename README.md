<p align="center">
  <img src="assets/logo.png" alt="Mellow Data logo" width="84" height="84">
</p>

<h1 align="center">Mellow Expiring Domain Visual Spam MCP</h1>

<p align="center">
  Wayback Machine historical snapshot and visual spam screening for active expiring GoDaddy and Dynadot closeout domains. Available over REST and Streamable HTTP MCP.
</p>

<p align="center">
  <a href="https://mellowdata.net/expiring-domain-spam-api">Product Page</a> &middot;
  <a href="https://domains.mellowdata.net/openapi.json">OpenAPI 3.1</a> &middot;
  <a href="https://domains.mellowdata.net/.well-known/mcp/server-card.json">MCP Server Card</a> &middot;
  <a href="https://domains.mellowdata.net/llms.txt">llms.txt</a>
</p>

---

## What Is Indexed

WHOIS history and backlink metrics often miss domains that were repurposed into offshore casino pages or PBN link farms before expiring. This API pulls historical Wayback Machine `/web/{ts}id_/` snapshots for active unexpired closeout listings and screens them with automated hijack checks and `Qwen2.5-VL-7B` visual classification.

- Rolling daily feed of active GoDaddy expiring closeout domains (with Dynadot hooks ready) and historical Wayback `/web/{ts}id_/` snapshots. Query `GET https://domains.mellowdata.net/v1/health` for the current active auction window and exact counts.
- Automated hijack screening flags casino/pharma spam and PBN link farms plus foreign-language repurposes and parked shells.
- Structured verdicts: `clean_legit`, `parked`, `pbn_link_farm`, `casino_pharma_hijack`, `foreign_repurpose`, `adult_malware`, and `unscored`, plus a `0` to `100` visual spam score.
- Full evidence links: every domain dossier includes direct Wayback `/web/{ts}id_/` snapshot URLs so you can inspect archived pages directly.

---

## MCP Tools

All four tools are read-only and run over Streamable HTTP (`POST` JSON-RPC 2.0) at `https://domains.mellowdata.net/mcp`. MCP discovery (`initialize`, `tools/list`) is public; tool calls (`tools/call`) require an API key in `X-API-Key` or `Authorization: Bearer <key>`.

| Tool | Scope | What It Does |
| --- | --- | --- |
| `search_expiring_domains` | API key | Filter active expiring closeout domains by TLD, spam classification, max spam score, age, price, or authority. |
| `inspect_domain_history` | API key | Return the full Wayback dossier for one domain, including pricing, spam verdict, and `/web/{ts}id_/` snapshot links. |
| `get_clean_domain_picks` | API key | List active closeout domains classified as `clean_legit` with low visual spam scores (default `<= 25`). |
| `get_dataset_health` | API key | Check live active auction window counts with snapshot totals and latest scoring timestamps. |

---

## Remote MCP Setup

### Claude Desktop & Cursor

Add this entry to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mellow-domain-spam": {
      "type": "http",
      "url": "https://domains.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

### VS Code

Add this entry to `.vscode/mcp.json`:

```json
{
  "servers": {
    "mellow-domain-spam": {
      "type": "http",
      "url": "https://domains.mellowdata.net/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## REST Quickstart

Check live active auction window and Wayback snapshot counts (public, no key required):

```bash
curl -s "https://domains.mellowdata.net/v1/health"
```

Browse active `.com` closeout domains:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://domains.mellowdata.net/v1/domains?tld=com&limit=10"
```

Fetch low-spam clean picks:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://domains.mellowdata.net/v1/clean-picks?max_spam_score=25&limit=10"
```

---

## Links & Related Mellow Data Servers

- Product Page: [mellowdata.net/expiring-domain-spam-api](https://mellowdata.net/expiring-domain-spam-api)
- Portal: [mellowdata.net](https://mellowdata.net)
- Public Datasets MCP: [mellow-data/mellow-data-mcp](https://github.com/mellow-data/mellow-data-mcp)
- Support: `hello@mellowdata.net`

## License

MIT. See [LICENSE](LICENSE).
