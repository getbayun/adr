# ADR-0060: Repository layout

- Status: Accepted
- Date: 2026-12-26

## Context

ADR-0001, ADR-0055 and ADR-0058 named the repositories `bayun`, `bayun-adr` and `bayun-mihon`. The organization is now called `getbayun`, so the prefix repeats it. The website also needs a place, and we considered splitting the server and app into separate repositories.

## Decision

| Repository | Contents |
|---|---|
| `getbayun/bayun` | server, app, API client, `openapi.json`, plan |
| `getbayun/adr` | decisions |
| `getbayun/website` | getbayun.com, once the site exists |
| `getbayun/mihon` | Mihon extension, from stage 3 |
| `getbayun/notes` | private notes, if needed |

- All except `notes` are public.
- The server and app stay in one repository. They are released separately, with tags such as `server-v0.1.0` and `app-v0.1.0`.
- Passwords and keys don't go into any repository, including the private one.
- This ADR replaces only the repository names in ADR-0001, 0055 and 0058. The rest of those decisions stands.

## Options considered

- `bayun-core` and `bayun-app`: independent histories, but every API change means two PRs in a fixed order and watching version compatibility.
- Private ADRs: contributors couldn't see the decisions their code has to follow.

## Consequences

- An API change, the client and the screen fit in one PR.
- CI runs only the checks for the folders that changed.
- The app can be moved out later with its history, for example when a separate team takes it over.
