# ADR-0028: MangaBaka as the first tracker

- Status: Proposed
- Date: 2026-12-26

## Context

The owner chose MangaBaka. State of the API, checked on 2026-12-26:

- A free public API for manga and light novels. OpenAPI 3.1 specification: `/api.json`.
- `/my` endpoints need a personal token (`x-api-key` header) or OAuth with the `library.read` and `library.write` scopes.
- `POST /v1/my/library/batch` creates entries or updates them partially, changing only the fields that were sent.
- Entry fields include `state`, `progress_chapter`, `progress_volume`, `rating`, `number_of_rereads`, `start_date`, `finish_date`, `is_private`.
- MangaBaka's own data is under CC BY-NC-SA 4.0. Data from AniList, MAL and others is subject to their terms.

Sources: <https://mangabaka.org/api>, <https://mangabaka.org/developers>, <https://mangabaka.org/developers/guides/bulk-library-writes>

## Decision

- MangaBaka is the first adapter, from stage 5.
- We start with a personal token for sign-in. Writes go through the batch endpoint.
- The adapter is for syncing the shelf and finding series. Fetching metadata for the catalogue falls under ADR-0045 and needs a separate ADR because of the license.
- The interface credits MangaBaka and its data providers as the source.

## Options considered

- AniList or MyAnimeList first: more popular, possible next adapters.
- OAuth from the start: more convenient, but every installation has a different callback address.

## Consequences

- The token is pasted by hand, once.
- The NC condition doesn't get in the way of a non-commercial project, as long as we don't include the data in the repository or the image (ADR-0057).
- **To check in the specification before coding:** rate limits (an external project gives 180 per minute for `/my`), fractional chapters, the list of `state` values, behaviour for merged or deleted series.
- For books the candidate is Hardcover, whose API covers editions and progress. A separate ADR in stage 9.
