# Security policy

## Reporting a vulnerability

Please report security issues privately — do not open a public issue with exploit details.

- **Email:** support@auditme.dev (PGP available on request)
- **Machine-readable policy:** https://www.auditme.dev/.well-known/security.txt
- **Preferred languages:** English (en)

Include what you found, how to reproduce it, and the impact you believe it has. We aim to acknowledge reports within a few business days and to keep you updated while a fix is prepared.

## Scope

- The live service at [auditme.dev](https://www.auditme.dev) and its APIs (`/api/v1/audit`, `/api/mcp`, Search Intelligence feeds).
- This showcase repository (documentation and links only; it contains no executable product code).

## Out of scope

- Automated scanner noise without a demonstrable issue.
- Reports about third-party services that merely link to AuditMe.
- Social-engineering or physical attacks against individuals.

## Notes on this repository

Documentation changes are reviewed before merge, and outbound links are verified against the live service. The product itself runs on Cloudflare Workers with Supabase (Postgres/Auth) behind it; details are in the [Privacy Policy](https://www.auditme.dev/privacy) and [Terms of Service](https://www.auditme.dev/terms).
