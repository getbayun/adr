# ADR-0058: Domain, organization and identifiers

- Status: Accepted
- Date: 2026-12-26

## Context

ADR-0055 settled the name Bayun and postponed the choice of a domain and app identifier. The domains bayun.app, bayun.org and bayun.com are taken. bayun.app hosts a downloadable Chinese app, and bayun.com a Chinese hosting company.

## Decision

- Domain: **getbayun.com**, bought on 2026-12-26.
- GitHub organization: **getbayun**, repositories `bayun`, `bayun-adr` and `bayun-mihon`.
- Docker image: `ghcr.io/getbayun/bayun`.
- App identifier on Android and iOS: `com.getbayun.app`. It doesn't change after publication.
- The product is called Bayun, not GetBayun. We give a description next to the name, such as "Bayun, self-hosted library for comics, books and audio".

## Options considered

- getbayun.app: more expensive from the second year and easy to confuse with bayun.app.
- kotbayun.com: more distinctive, but longer.

## Trademark check

The owner checked TMview on 2026-12-26:

- "bayun", classes 9 and 42: no results in the EU, USA, Poland or WIPO. He found an expired mark "bayuns" (Germany), a logo "bayün" (Turkey) and longer names in China.
- "baiyun": no classes 9 and 42 in the EU, USA, United Kingdom, Italy, Sweden or WIPO.
- Not checked: `bajun`, `bayoun` and the details of the Turkish mark.

## Consequences

- We assessed the risk as low for a non-commercial project. This is not a legal opinion.
- Losing the domain would be dangerous for users, so it renews automatically.
- The server doesn't depend on this domain to work (ADR-0057).
