# ADR-0072: Running the server

- Status: Proposed
- Date: 2026-12-27

## Context

The server gets its first program that someone starts. It has no screen until stage 4, and it may be reachable from the internet. A typical home for it is a small computer with Docker.

## Decision

**Settings**

- What the server needs before it opens the database comes from environment variables. Everything else, such as libraries and accounts, is in the database and changes through the API.

| Variable | Meaning | Default |
|---|---|---|
| `BAYUN_DATA_DIR` | the database and everything that can't be rebuilt | none, required |
| `BAYUN_CACHE_DIR` | thumbnails, which can be deleted | `cache` in the data folder |
| `BAYUN_LISTEN` | address and port | `127.0.0.1:7296` |
| `BAYUN_TRUSTED_PROXIES` | addresses of proxies whose `X-Forwarded-For` is believed | none |
| `BAYUN_LOG` | how much is logged | `info` |

- An unknown variable that starts with `BAYUN_`, or a wrong value, stops the start with a clear message.

**Accounts**

- A command on the server creates the first administrator: `bayun admin create <login>`. `bayun admin reset-password <login>` sets a new password.
- Both ask for the password or read it from standard input. It is never an argument, because arguments stay in the history of the shell.
- They also work while the server is running. In Docker: `docker exec -it bayun bayun admin create <login>`.
- The API never creates the first account.

**Network**

- The server speaks plain HTTP. HTTPS comes from a proxy in front of it, such as Caddy.
- `GET /health` answers without a token and says only whether the server works.

**Running**

- Logs go to standard output. They never hold passwords, tokens or codes. They can hold paths of files.
- When asked to stop, the server finishes the current requests and the file it is reading.

**Docker**

- One Linux image for amd64, the first one we test. It listens on all addresses of the container, keeps data in `/data` and thumbnails in `/cache`, and doesn't run as root.
- Libraries are mounted read-only.
- Publishing the image is a separate decision of the owner.

## Options considered

- An open page "create the first account": convenient, but it gives the server to whoever opens it first.
- A default login and password: many people would never change them.
- A configuration file: good for many settings, but there are five, and Docker passes variables without another mounted file.
- HTTPS in the server: one part less, but certificates and their renewal are a lot of code that a proxy already has.

## Consequences

- The first start needs one command in a terminal.
- Without a proxy, passwords and tokens travel unencrypted. That is acceptable only at home, and the documentation has to say so.
- Without `BAYUN_TRUSTED_PROXIES`, all requests through a proxy look like one client, so limits on attempts are shared.
- Resetting a password doesn't disconnect devices. They are revoked separately.
- Windows, macOS and arm64 stay possible, but we don't package or test them in stage 2.
