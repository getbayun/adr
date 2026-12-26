# ADR-0055: The product is called Bayun

- Status: Accepted
- Date: 2026-12-26

## Context

The product is aimed at an international audience (ADR-0054). The name should be easy to pronounce, free of bad associations, and may come from mythology. It must not suggest a connection with similar projects (ADR-0002, ADR-0034).

## Decision

- The name is **Bayun**, after the storytelling cat of East Slavic folk tales. Telling stories aloud links books and audiobooks, and in Polish the name brings to mind *bajka* (a fairy tale) and *bajanie* (storytelling).
- Repositories: `bayun`, `bayun-adr`, `bayun-mihon`.
- Rust and Dart packages have the prefix `bayun_`.
- We set the mobile app identifier after choosing a domain.

## Options considered

- Tomoteka: understandable in Polish, not in English.
- Nidaba: a good meaning, a weaker association and a less accepted form of the name.
- Kvasir, Veles, Munin, Ratatoskr: taken or misleading.
- Fabula, Nisaba, Ogma, Skalda: products or companies with these names exist.

## Consequences

- The name was free on npm, crates.io and PyPI on 2026-12-26.
- A company called Bayun Systems (data protection) exists. **Before publication**, trademarks must be checked in TMview, UPRP and USPTO, and a commercial version would need a patent attorney.
- Domains, app stores, GitHub and pub.dev also need checking, as do associations in Turkish, Arabic and Indonesian.
- If a trademark turns out to be an obstacle, a new ADR changes the name. That is why we don't put it in the database schema or API paths.
