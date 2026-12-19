<!-- Public showcase for AuditMe (auditme.dev). This repository intentionally contains no product source code: it is the citable, linkable front door to the live service. -->

<div align="center">

<img src="banner.svg" alt="AuditMe — SEO, GEO and AEO audit platform" width="100%">

# AuditMe

**AI-powered SEO, GEO & AEO audit platform**

Instant technical audits, AI-citation intelligence, shareable score badges,
REST & MCP APIs for agents, and a verified Search Intelligence feed —
built for businesses that need to be found, quoted, and chosen.

[![Website](https://img.shields.io/badge/Website-auditme.dev-10A37F)](https://www.auditme.dev/)
[![Search Intelligence](https://img.shields.io/badge/Search%20Intelligence-Live%20Feed-38BDF8)](https://www.auditme.dev/search-updates)
[![MCP](https://img.shields.io/badge/MCP-20%20tools-818CF8)](https://www.auditme.dev/docs/mcp)
[![REST API](https://img.shields.io/badge/REST%20API-OpenAPI%203.1-10A37F)](https://www.auditme.dev/openapi)
[![License](https://img.shields.io/badge/License-Proprietary-lightgrey)](LICENSE.md)

[Live product](https://www.auditme.dev) · [Free tools](https://www.auditme.dev/free-seo-tools) ·
[API docs](https://www.auditme.dev/api-docs) ·
[MCP](https://www.auditme.dev/docs/mcp) · [For agents](https://www.auditme.dev/for-agents) ·
[Badges](https://www.auditme.dev/badges) ·
[Search Intelligence](https://www.auditme.dev/search-updates)

</div>

> **About this repository:** this is the public showcase for AuditMe — product information, live feed links, and citation metadata. The AuditMe source code is proprietary and maintained in a private repository; the service itself is live at [auditme.dev](https://www.auditme.dev). Nothing in this repository is the product — everything here points at the real, running service.

---

## Contents

- [At a glance](#at-a-glance)
- [What AuditMe does](#what-auditme-does)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Search Intelligence feeds](#search-intelligence-feeds)
- [For AI agents](#for-ai-agents)
- [Badges](#badges)
- [Cite and share](#cite-and-share)
- [Support](#support)
- [FAQ](#faq)
- [License](#license)

## At a glance

| Fact | Value |
|---|---|
| Automated audit checks | **159** |
| Audit categories | **16** |
| Weighted scoring dimensions | **7** |
| Free standalone tools | **86** |
| MCP tools / resources / prompts | **20 / 6 / 4** |
| Languages | English · Deutsch · Español · Português |
| Search Intelligence formats | RSS 2.0 · Atom · JSON Feed · CSV · JSON API |
| Hosting | Cloudflare Workers (OpenNext) |

## What AuditMe does

- **Instant SEO audits** — score, prioritized issues, and fix recommendations across technical SEO, performance, schema, content quality, and accessibility, with shareable reports and PDF export. Start with the [Website SEO Checker](https://www.auditme.dev/website-seo-checker) or browse all [86 free tools](https://www.auditme.dev/free-seo-tools).
- **AI visibility (GEO / AEO)** — deterministic checks for AI crawler access, robots.txt policy (Content-Signal), `llms.txt`, answer structure, and entity clarity for ChatGPT, Claude, Perplexity, Google AI, and Bing Copilot. See the [AI Visibility Scanner](https://www.auditme.dev/ai-visibility) and the [AI crawler-access checker](https://www.auditme.dev/ai-crawler-checker).
- **Search Intelligence** — a verified, continuously updated feed of official search & AI platform changes with TL;DRs, impact ratings, and a direct link to the original official source on every entry. Documentation changes are labelled as documentation changes — never dressed up as confirmed algorithm updates.
- **Shareable badges** — embeddable score badges in five styles with dark/light variants that update after every re-audit. See [Badges](#badges).
- **REST + MCP APIs** — an [OpenAPI 3.1 spec](https://www.auditme.dev/openapi) and a **Model Context Protocol** server (20 tools, 6 resources, 4 prompts; protocol `2026-07-28`) so AI agents can run the same audit engine from code.
- **CMS integrations** — connect WordPress via the REST API and apply meta/schema fixes directly to the site; no plugin required.
- **Evidence-first reporting** — every finding carries its observed data and a tier (MEASURED / INFERRED / UNAVAILABLE). The full method is published: [audit methodology](https://www.auditme.dev/methodology).

## How it works

```mermaid
flowchart LR
    A["Your URL"] --> B["Server-side crawl<br/>(HTML, headers, robots.txt)"]
    B --> C["159 checks · 16 categories<br/>7 weighted dimensions"]
    C --> D["Evidence-tiered findings<br/>MEASURED / INFERRED / UNAVAILABLE"]
    D --> E["Score, priorities, exact fixes"]
    E --> F["Shareable report · PDF · badge"]
    E --> G["REST API + MCP server<br/>for agents & pipelines"]
    H["Official platform feeds"] --> I["Search Intelligence<br/>verified, source-linked"]
    I --> G
```

1. **Paste any public URL** — no signup, no install. The crawler fetches the page the way a search engine would see it.
2. **Read the evidence, not just a number** — each failed check shows what was observed, why it matters, and the concrete fix.
3. **Verify the fix** — re-run the same URL after applying changes; the score and the observed values move only when the page actually changed.

## Quick start

### In the browser

Run a free audit at [auditme.dev](https://www.auditme.dev) — one free full audit per day, no account needed. Or start from the [86 free tools](https://www.auditme.dev/free-seo-tools) and pick the exact job you need done.

### REST API — one `curl`, no key required

```bash
curl -s "https://www.auditme.dev/api/v1/audit?url=https://example.com"
```

Anonymous requests are limited to **10 requests/minute per IP**; an optional free account API key (`x-api-key` header) raises the shared REST + MCP limit to 30/minute. Full reference, parameters, and error codes: [API documentation](https://www.auditme.dev/api-docs) · machine-readable contract: [OpenAPI spec](https://www.auditme.dev/openapi).

### MCP — give your agent the same engine

Streamable HTTP endpoint: `https://www.auditme.dev/api/mcp` (public read-only tools need no key). Generic client configuration:

```json
{
  "mcpServers": {
    "auditme": {
      "url": "https://www.auditme.dev/api/mcp",
      "transport": "streamable-http"
    }
  }
}
```

Client-specific variants (OpenCode, Perplexity, authenticated access) and a copy-paste setup prompt live on the [For agents](https://www.auditme.dev/for-agents) page; the tool catalog is documented at [docs/mcp](https://www.auditme.dev/docs/mcp).

### Search Intelligence API

```bash
curl -s "https://www.auditme.dev/api/search-updates?limit=20" | jq '.items[].title'
curl -s "https://www.auditme.dev/api/search-updates?platform=Google&impact=high" | jq '.items[].title'
curl -s "https://www.auditme.dev/api/search-updates?topic=AI+Search" | jq '.items[].title'
```

Filters: `platform`, `topic`, `type`, `impact`, `q`, `limit`, `offset`.

## Search Intelligence feeds

Machine-readable formats for humans, agents, and newsroom tooling — every entry links its original official source; community signals, when present, are labelled **unofficial** and never presented as official announcements:

| Format | Endpoint |
|---|---|
| RSS 2.0 | https://www.auditme.dev/search-updates/rss.xml |
| Atom | https://www.auditme.dev/search-updates/atom.xml |
| JSON Feed | https://www.auditme.dev/search-updates/feed.json |
| CSV export | https://www.auditme.dev/search-updates/export.csv |
| JSON API | https://www.auditme.dev/api/search-updates |
| Topic hubs | https://www.auditme.dev/search-updates/topics/seo |
| Platform guides | https://www.auditme.dev/search-updates/platforms |
| Site map for agents | https://www.auditme.dev/llms.txt |

**Subscribe in one click:** [Add to Feedly](https://feedly.com/i/subscription/feed%2Fhttps%3A%2F%2Fwww.auditme.dev%2Fsearch-updates%2Frss.xml) · [Add to Inoreader](https://www.inoreader.com/feed/https%3A%2F%2Fwww.auditme.dev%2Fsearch-updates%2Frss.xml) · or import [`auditme-feeds.opml`](auditme-feeds.opml) (Search Intelligence RSS + Atom and the AuditMe Blog feed) into any reader — Feedly, Inoreader, NewsBlur, The Old Reader, NetNewsWire, FreshRSS, Miniflux all accept OPML.

## For AI agents

AuditMe is built to be discovered and cited accurately by machines:

| Surface | URL | Purpose |
|---|---|---|
| MCP server card (discovery) | https://www.auditme.dev/.well-known/mcp.json | Endpoint, transport, protocol version |
| MCP server card (full) | https://www.auditme.dev/.well-known/mcp/server-card.json | Exact tool/resource/prompt inventory |
| AI agent card | https://www.auditme.dev/.well-known/agent-card.json | Capabilities and counts for agents |
| Agent site map | https://www.auditme.dev/llms.txt | Curated map of citable pages and APIs |
| OpenAPI contract | https://www.auditme.dev/openapi | REST API reference (OpenAPI 3.1) |

Citation guidance: cite the canonical page URL, attribute AuditMe, keep source facts separate from AuditMe's editorial analysis, and always also link the original official source provided in each Search Intelligence entry. There is no ranking or citation guarantee — AuditMe makes accurate, dated, source-linked facts easy to find, read, and reuse.

## Badges

Show your real AuditMe score on your own site — free, no JavaScript, no tracking, always current:

<p>
  <a href="https://www.auditme.dev/badges"><img alt="AuditMe — Free SEO Audit badge (dark)" src="https://www.auditme.dev/api/badge?theme=dark" height="28"></a>
  <a href="https://www.auditme.dev/badges"><img alt="AuditMe — Free SEO Audit badge (light)" src="https://www.auditme.dev/api/badge?theme=light" height="28"></a>
</p>

Run an audit, then grab your per-audit score badge (five styles, dark/light, optional grade and label, GitHub `<picture>` auto-theme snippet) from the [badges](https://www.auditme.dev/badges) page or the Share card on your report.

## Cite and share

Use the **Cite this repository** button above (powered by [`CITATION.cff`](CITATION.cff)), or copy:

> Tymchenko, Eduard (2026). *AuditMe — AI-Powered SEO, GEO & AEO Audit Platform*. https://www.auditme.dev

Found it useful? Share it: [X / Twitter](https://twitter.com/intent/tweet?text=AuditMe%20%E2%80%94%20AI-powered%20SEO%2C%20GEO%20%26%20AEO%20audits%20with%20a%20verified%20Search%20Intelligence%20feed%3A&url=https%3A%2F%2Fwww.auditme.dev) · [LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fwww.auditme.dev) · ★ Star this repository on GitHub.

## Support

- Email: support@auditme.dev
- Help Center: https://www.auditme.dev/help
- FAQ: https://www.auditme.dev/faq
- Telegram: https://t.me/Edzzy91
- Security reports: https://www.auditme.dev/.well-known/security.txt (see also [`SECURITY.md`](SECURITY.md) in this repository)

For documentation or feed corrections, please open an issue in this repository — see [`CONTRIBUTING.md`](CONTRIBUTING.md).

## FAQ

<details>
<summary><strong>Is the AuditMe source code available here?</strong></summary>

No. AuditMe is proprietary software; this repository is a public showcase (product information, live links, citation metadata) with no source code. The service is live at [auditme.dev](https://www.auditme.dev).
</details>

<details>
<summary><strong>Is the API really free without a key?</strong></summary>

Yes. The REST audit endpoint and the public MCP tools work without an API key (10 requests/minute per IP). An optional account key raises the shared limit to 30/minute. Details: [API documentation](https://www.auditme.dev/api-docs).
</details>

<details>
<summary><strong>Does AuditMe guarantee rankings or AI citations?</strong></summary>

No — and no honest tool can. AuditMe measures observable technical, content, performance, and AI-readiness signals and converts them into prioritized fixes. Whether an AI engine cites a page depends on that engine; AuditMe reports readiness signals, not guaranteed outcomes. See the [methodology](https://www.auditme.dev/methodology).
</details>

<details>
<summary><strong>Are Search Intelligence entries verified?</strong></summary>

Every published entry is checked against the platform's original official announcement and links to it. Source facts are kept separate from AuditMe's own analysis, documentation changes are typed as documentation changes (never as confirmed algorithm updates), and community signals are labelled unofficial.
</details>

<details>
<summary><strong>Which languages does AuditMe support?</strong></summary>

English, Deutsch, Español, and Português — for example [auditme.dev/de](https://www.auditme.dev/de), [auditme.dev/es](https://www.auditme.dev/es), and [auditme.dev/pt](https://www.auditme.dev/pt).
</details>

## License

Proprietary. The content of this showcase repository is © 2026 AuditMe, all rights reserved. The AuditMe service is governed by the [Terms of Service](https://www.auditme.dev/terms). See [`LICENSE.md`](LICENSE.md) for details.

[![M8ven Score](https://m8ven.ai/badge/mcp/edo911-auditme-8emdqu?v=0d186c26e6472bd4abd7bfc88735d2fe)](https://m8ven.ai/mcp/edo911-auditme-8emdqu?s=readme)
