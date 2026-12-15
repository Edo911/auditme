# Contributing to the AuditMe showcase

Thank you for helping keep this page accurate. This repository is the **public showcase** for [AuditMe](https://www.auditme.dev) — documentation, links, and citation metadata only. It contains **no product source code** (the product is proprietary and developed privately), so contributions here are about correctness of what is written, linked, and cited — not features.

## What is welcome

- **Fixes to facts and links** — a changed endpoint, a moved page, a stale number. Check the live URL before submitting; every link in the README should resolve.
- **Feed corrections** — if a Search Intelligence entry misattributes a source, uses a wrong official URL, or labels something unofficial as official (or vice versa), open the feed-correction issue template with the entry URL and the official source.
- **Clarity improvements** — better wording, missing quick-start steps, translations notes.
- **New documentation** — short, verifiable additions (for example a worked MCP client config) that you have actually tested against the live endpoints.

## Ground rules

1. **Never fabricate.** No invented metrics, prices, uptime figures, customer counts, or guarantees. If a number appears on auditme.dev, it must match the live product pages (for example the audit methodology and product facts) — link the source page in your PR description.
2. **No ranking or citation promises.** AuditMe reports readiness signals; do not add copy implying guaranteed rankings, traffic, or AI citations.
3. **Keep unofficial things labelled unofficial.** Community signals (Hacker News, Medium, forums) must stay marked as unofficial wherever mentioned.
4. **Showcase only.** Pull requests that add product code, assets copied from the private repository, or secrets will be closed. Never commit API keys, tokens, or personal data.
5. **Small, focused PRs.** One logical change per PR, with a short summary of what changed and how you verified it (URLs fetched, endpoints tested).

## Before opening a PR

- Fetch every URL you touched and confirm it returns 200 (or an intentional redirect).
- Render the markdown locally (any Markdown preview) and check tables, collapsible sections, and anchors.
- Make sure relative links (`LICENSE.md`, `SECURITY.md`, this file) still resolve inside the repository.

## Reporting something else

- Product bugs or feature requests: use the [Help Center](https://www.auditme.dev/help) or email support@auditme.dev — the live team reads those daily.
- Security issues: follow [`SECURITY.md`](SECURITY.md); do not open a public issue with exploit details.
