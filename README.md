<p align="center">
  <img src="assets/logo.png" alt="Mellow Data logo" width="84" height="84">
</p>

<h1 align="center">Mellow Expiring Domain Visual Spam MCP</h1>

<p align="center">
  Wayback Machine historical snapshot and visual spam screening for expiring GoDaddy and Dynadot closeout domains. Available over REST and Streamable HTTP MCP.
</p>

<p align="center">
  <a href="https://mellow-data-portal.pages.dev">Mellow Data Portal</a> &middot;
  <a href="https://mellow-domain-spam.mellow-data.workers.dev/openapi.json">OpenAPI 3.1</a> &middot;
  <a href="https://mellow-domain-spam.mellow-data.workers.dev/.well-known/mcp/server-card.json">MCP Server Card</a> &middot;
  <a href="https://mellow-domain-spam.mellow-data.workers.dev/llms.txt">llms.txt</a>
</p>

---

## What Is Indexed

WHOIS history and backlink metrics often miss domains that were repurposed into offshore casino pages or PBN link farms before expiring. This API pulls historical Wayback Machine `/web/{ts}id_/` snapshots for active closeout listings and screens them with automated hijack checks and Qwen2.5-VL-7B visual classification.

- **105+ GoDaddy closeout domains** indexed on Cloudflare D1 with `284` historical Wayback `/web/{ts}id_/` snapshots (with Dynadot closeout and auction hooks ready).
- **Automated hijack screening** flagging casino and pharma spam, PBN link farms, foreign language repurposes, and parked shells.
- **Structured verdicts:** `clean_legit`, `parked`, `pbn_link_farm`, `casino_pharma_hijack`, `foreign_repurpose`, `adult_malware`, and `unscored`, plus a `0` to `100` visual spam score.
- **Full evidence links:** Every domain dossier includes direct Wayback `/web/{ts}id_/` snapshot URLs so you can inspect the archived pages yourself.

---

## MCP Tools

All four tools are read-only and run over Streamable HTTP (`POST` JSON-RPC 2.0) at `https://mellow-domain-spam.mellow-data.workers.dev/mcp`.

| Tool | Auth | What It Does |
| --- | --- | --- |
| `search_expiring_domains` | Free preview (5 rows) | Filter expiring closeout domains by TLD, spam classification, max spam score, age, price, or authority. |
| `inspect_domain_history` | Free preview | Return the full Wayback dossier for one domain, including pricing, spam verdict, and `/web/{ts}id_/` snapshot links. |
| `get_clean_domain_picks` | Free preview (5 rows) | List closeout domains classified as `clean_legit` with low visual spam scores (default `<= 25`). |
| `get_dataset_health` | Free | Check live domain counts, snapshot totals, classification counts, and latest listing dates. |

---

## Remote MCP Setup

No API key is required for 5-row preview searches. Pass a paid key in `X-API-Key` for full pagination.

### Claude Desktop & Cursor

Add this entry to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mellow-domain-spam": {
      "type": "http",
      "url": "https://mellow-domain-spam.mellow-data.workers.dev/mcp"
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
      "url": "https://mellow-domain-spam.mellow-data.workers.dev/mcp"
    }
  }
}
```

### Passing an Optional API Key

Include `X-API-Key` in `headers` for full paginated access:

```json
{
  "mcpServers": {
    "mellow-domain-spam": {
      "type": "http",
      "url": "https://mellow-domain-spam.mellow-data.workers.dev/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## REST Quickstart

Check live domain and Wayback snapshot counts:

```bash
curl -s "https://mellow-domain-spam.mellow-data.workers.dev/v1/health"
```

Browse active `.com` closeout domains (free 5-row preview):

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://mellow-domain-spam.mellow-data.workers.dev/v1/domains?tld=com&limit=3"
```

Inspect a single domain's Wayback `/web/{ts}id_/` snapshots and screening summary:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://mellow-domain-spam.mellow-data.workers.dev/v1/domains/pjac-corp.com"
```

Fetch low-spam clean picks:

```bash
curl -s -H "X-API-Key: YOUR_API_KEY" "https://mellow-domain-spam.mellow-data.workers.dev/v1/clean-picks?tld=com&limit=3"
```

---

## Related Mellow Data Servers

- **Mellow Data MCP (6 Public Datasets, 95,722 Rows):** [mellow-data/mellow-data-mcp](https://github.com/mellow-data/mellow-data-mcp)
- **Mellow Visual IP Watch MCP (UKIPO + WIPO Hague):** [mellow-data/mellow-ip-watch-mcp](https://github.com/mellow-data/mellow-ip-watch-mcp)
- **Mellow Arabic Official Gazette MCP (Qatar + Egypt):** [mellow-data/mellow-arabic-gazette-mcp](https://github.com/mellow-data/mellow-arabic-gazette-mcp)
- **Live Portal:** [mellow-data-portal.pages.dev](https://mellow-data-portal.pages.dev)
- **Support:** `y4gamer2@gmail.com`

## License

MIT. See [LICENSE](LICENSE).
