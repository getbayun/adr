# ADR-0095: The client says which image formats it can show

- Status: Proposed
- Date: 2026-12-29

## Context

The server sends the original image of a page (ADR-0017). ADR-0075 lets a client ask for a page in JPEG XL as JPEG. That needs one option for each format: JPEG XL today, AVIF tomorrow, and later others. Each client would also have to know which formats the server can convert.

It should be the other way round. The client knows what it can show, and the server knows what the file is and what it can make of it.

## Decision

**The request**

- A client can add a list of formats to the address of a page: `?formats=jpeg,png,webp,gif`. The names are the media types without `image/`.
- The server leaves out names that it doesn't know, so a new client works with an older server.

**What the server sends**

| The page | The answer |
|---|---|
| There is no list | The original |
| Its format is on the list | The original, unchanged |
| Its format isn't on the list, the server can convert it, and `jpeg` is on the list | A JPEG with quality 90 |
| Anything else, such as an AVIF today, or a page that is damaged or too large to convert | The original |

- So the list never makes things worse: when the server can't help, the client gets the same as without the list. `Content-Type` tells it what came, and it can still try, because some systems show more than the app can be sure of.
- The server only makes JPEG, because every client that shows comics can show it. It converts one page at a time, with the memory limits from ADR-0074.
- At first it converts JPEG XL. When it learns to read AVIF, nothing changes in the API or in the clients.

**Copies**

- The original has the same `ETag` with and without a list. A converted page has its own, which also changes when the way of converting changes.
- The list is in the address, so a copy kept by a browser or a proxy never goes to a client with another list.

**The app**

- It always sends the list of formats that Flutter shows on every system: JPEG, PNG, WebP and GIF.
- Thumbnails stay JPEG and have no list.

This replaces the way of asking from ADR-0075. The rest of ADR-0075 stays: the original is the default, and the server never converts a page without being asked.

## Options considered

- An option for each format, such as `convert_jxl`: simple for one format, but the list of options grows and every client has to follow it.
- The `Accept` header: made for this. But browsers and libraries fill it in on their own, often with `*/*`, so the server can't tell a choice from a default. A page could lose quality without anyone knowing. Copies also need `Vary: Accept`, and an address opened by hand can't show what a client gets.
- An error when the server can't convert a page: clear, but it would hide an AVIF from a phone that can show it.
- WebP as the target: smaller, but the library that we use writes it only without loss (ADR-0074).
- A list saved once for the device: shorter addresses, but the same address would give different images, and an update of the app or system would need another request.

## Consequences

- A new format on the server or in a client is a change in one place.
- Mihon and other clients without a list work as before.
- Converting takes the time of the server on every view that isn't in a client's memory. We still have to measure it on a small home server.
- A client that sends a list too short gets pages of lower quality than it could. The API description says to list everything it can show.
