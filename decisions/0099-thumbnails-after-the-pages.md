# ADR-0099: Thumbnails come after the pages of a download

- Status: Proposed
- Date: 2026-12-30

## Context

ADR-0097 says that a volume is ready when all of it is there, together with the small images for the grid of pages. The first trial of the queue on a tablet showed what this costs. All 60 pages of a made-up volume came in 1.2 seconds, but the server needed about a second for each small image, because it makes them one at a time (ADR-0093). A volume of 200 pages would wait for minutes until someone could read it without a network, and it would hold up the next one in the queue.

## Decision

This changes one point of ADR-0097. The rest of it stays.

- A volume is **ready** when its pages, its cover and what the reader needs to know are on the device. Someone can read it from then on.
- The small images still come from the server. They are downloaded later, in the same queue, after the pages of everything that waits. A new download goes before them.
- They have their own progress. Under a ready volume "Downloads" says, for example, "Thumbnails 120 of 200", also while they wait for the network. Pausing the queue pauses them too.
- A small image that doesn't come isn't an error of the volume. The app tries again the next time it starts, or when the person asks for it.
- While one is missing, the grid shows the page from the device, made smaller only for the screen and not saved. It shrinks one page at a time. In place of a very large page it shows an empty tile until the small image comes.

## Options considered

- **The app makes small images from its pages and saves them:** nothing to wait for and less work for the server. But the same thing would be made in two places, with two sets of mistakes and images that can differ.
- **Only shrunk pages, without small images from the server:** the least code. But a large progressive JPEG has to be read whole before it can be made smaller, see below.
- **As in ADR-0097:** simple to explain, but a volume that can be read already would look unfinished for minutes.

## Consequences

- A volume can be read within seconds, and the next one doesn't wait.
- The grid of a volume that has just come can fill more slowly than later.
- We measured the shrinking to a width of 240 pixels with our own noisy images, on a laptop with the engine of Flutter. The numbers are medians of 6 runs:

  | Page | Ordinary JPEG | Progressive JPEG |
  |---|---|---|
  | 1400 × 2000 | 20 ms | 56 ms |
  | 2800 × 4000 | 68 ms | 232 ms |
  | 5000 × 7000 | 132 ms | 1394 ms |

  Progressive ones also took much more memory. That is why only one page at a time is made smaller.
- To check on a tablet: the same times, and from which size a page is too large for this.
