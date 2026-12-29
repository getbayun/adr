# ADR-0096: Thumbnails of large JPEG pages

- Status: Accepted
- Date: 2026-12-29

## Context

The server doesn't unpack an image that has over 40 million pixels or needs over 256 MB (ADR-0074). For a progressive JPEG that means about 27 million pixels. In one real comic of 185 pages, 42 pages are over the limit, and the grid of thumbnails (ADR-0093) has holes there.

A JPEG stores blocks of 8 × 8 pixels. A decoder can make a smaller image from each block at once, instead of making the whole page and then throwing most of it away. The library that already reads our JPEG files, `zune-jpeg`, can do this in the version that we have, but we don't use it.

We measured it next to two other decoders, on images made for the test and one thread of a laptop. The time is the whole way from the file to the thumbnail.

| JPEG | Now | `zune-jpeg`, smaller at once | `jpeg-decoder` | `libjpeg-turbo` |
|---|---|---|---|---|
| Progressive, 8400 × 4200, full colour | 4.9 s, 322 MB | 1.2 s, 207 MB | 0.9 s, 206 MB | 0.5 s, 204 MB |
| Progressive, 16000 × 4200, reduced colour | 7.8 s, 407 MB | 0.8 s, 204 MB | 0.9 s, 198 MB | 0.6 s, 196 MB |
| Usual, 8400 × 4200, reduced colour | 3.0 s, 118 MB | 0.13 s, 7 MB | 0.14 s, 5 MB | 0.08 s, 4 MB |
| Usual, 1600 × 2400, reduced colour | 0.19 s, 20 MB | 0.02 s, 2 MB | 0.05 s, 2 MB | 0.03 s, 2 MB |

The times are the middle ones of three. We couldn't see a difference between the thumbnails.

A progressive JPEG still needs a lot of memory, whatever the library. It comes in passes over the whole page, so the decoder has to keep all of its numbers until the last pass.

## Decision

- The server unpacks a JPEG at once at a smaller size: the smallest eighth of the page that is still at least twice as large as the thumbnail. The rest of the way stays the same as today.
- It uses `zune-jpeg`, which we already have. It becomes a direct dependency, in the same version as the one that comes with our image library.
- This works for thumbnails of pages and covers. When `zune-jpeg` can't make a JPEG smaller, for example one without loss, the server unpacks it as today.
- The limit of 256 MB stays. For a JPEG the server works out the memory from what the smaller way needs, together with how the colours are stored.
- The limit of pixels for a JPEG grows from 40 to 100 million, because it now only guards the time. Other formats keep 40 million.
- Covers get a new version of the rules (ADR-0074), so the server makes them again once, in the background. Covers that were too large then get their chance too.

## Options considered

- `libjpeg-turbo`, through a binding: the fastest, by up to a half. But it needs the same memory, so it wouldn't show a single page more. It is written in C, and the server opens files that come from anywhere, so an error in it could be a hole in the server. Every build would also need a C compiler, CMake and NASM.
- `jpeg-decoder`: written in Rust, with similar results. It would be one more library for something that we already have.
- A higher limit of memory: the simplest, but such a page needs over 300 MB, and a small home server may not have it.
- A thumbnail from only the first passes of a progressive JPEG: they already give a rough image, but the decoder still keeps space for the whole page.

## Consequences

- In the comic from the beginning, 37 of the 42 pages get a thumbnail. The other five have between 52 and 67 million pixels in full colour and need 340 to 460 MB, so they keep the picture that says there is no thumbnail.
- Thumbnails of usual pages are made several times faster too.
- PNG, WebP and JPEG XL don't have such a shortcut, so nothing changes for them. We will come back to the time it takes to make and load images.
- We have to keep `zune-jpeg` in the same version as our image library, or the server would have two copies of it.
