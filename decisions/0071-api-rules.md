# ADR-0071: Rules of the API

- Status: Accepted
- Date: 2026-12-27

## Context

ADR-0011 chooses REST with OpenAPI, but not how the answers look. Without common rules each endpoint would do it in its own way, and clients would need code for every difference. The rules are cheapest to set before the first endpoint.

## Decision

**Values**

- Names of fields and parameters are in English and in `snake_case`. One thing has one name everywhere, for example `library_id`.
- An ID is text, such as `"1234"`. Clients don't read anything from it. This lets us change the kind of ID later.
- A moment is RFC 3339 text in UTC with milliseconds, such as `"2026-12-27T01:55:08.123Z"`. Its name ends with `_at`. Clients show it in local time.
- A date of publication is text and can be incomplete: `"2026"`, `"2026-05"` or `"2026-05-14"`.
- Every field is always in the answer. An unknown value is `null`, and an empty list is `[]`. In `PATCH`, a field that is left out stays as it was, and `null` clears it.

**Lists**

- A list with pages has the shape `{"items": [], "next_cursor": null}`. The cursor is `null` at the end. Clients send it back unchanged and don't look inside.
- `limit` is 50 by default and at most 200.
- A filter has the same name and meaning in every list. Several filters narrow the result.

**Errors**

- Every error is `application/problem+json` (RFC 9457). Clients recognise it by `type`, such as `https://getbayun.com/problems/not-found`, and never by the text. That address is a name and doesn't have to open a page.
- An unknown parameter, an unknown field in the request or a wrong value gives 400, so that a typo in a filter doesn't return the whole library.
- No valid token gives 401. An administrator's operation gives 403 to a reader. Content that isn't available gives 404 (ADR-0033). Too many attempts give 429 with `Retry-After`.

**Changes**

- Clients have to accept fields and values they don't know, for example a new `format`.
- `/api/v1` can change until server version 1.0. After that it only gets additions that don't break clients. Anything else needs `/api/v2`.

**Checks**

- `openapi.json` is in the repository, and a test compares it with the code.
- CI checks it with the `vacuum` linter (MIT) and our own rules for lists, names, dates and errors.
- What the description can't show, such as rejected parameters, is tested over HTTP.

## Options considered

- JSON:API: a ready standard, but its envelope of `data`, `attributes` and `relationships` makes clients and generated code harder to use. Its main advantage, choosing related data, isn't needed for a few known screens.
- Numbers as IDs: shorter, but clients would depend on them.
- Times as numbers of milliseconds, as in the database: compact, but hard to read, and easy to mistake for seconds.
- Page numbers instead of a cursor: a new series would move the others, so one could be shown twice or left out.
- Leaving out empty fields: smaller answers, but a client can't tell an unknown value from an older server.

## Consequences

- One piece of client code handles every list and error.
- A list has no total count and no jump to page 7. A count can be added later without breaking clients.
- An older server rejects a newer client that sends a parameter it doesn't know.
- After 1.0, CI should also detect changes that break clients. We choose the tool then.
