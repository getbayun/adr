# ADR-0074: Creating thumbnails

- Status: Proposed
- Date: 2026-12-27

## Context

ADR-0017 says that thumbnails are created once, during the scan, when the file is being read anyway. Since ADR-0069, a scan reads only the list of files in the archive, so it doesn't read the cover any more. ADR-0017 also doesn't say which sizes there are, what happens to unusual covers, or how much memory a cover may take.

An image can have a small file and a huge number of pixels. Unpacking it can take all the memory of the server and stop it.

We created thumbnails of the covers of 333 real comics on one processor core. All but one worked, and that one was AVIF. Each took about 80 ms on average, without waiting for the disk, and the largest had 32 million pixels. We also unpacked made-up images:

| Image | Memory with the file and making it smaller |
|---|---|
| JPEG, 40 million pixels | 180 MB |
| PNG, 40 million pixels | 230 MB |
| JPEG XL, 40 million pixels | 177 to 246 MB |
| Progressive JPEG, 40 million pixels | 377 MB, although the limit of the decoder was 256 MB |
| PNG and JPEG with a false header, over 3 billion pixels | rejected before unpacking |

In the same 333 comics, 31 covers were wide. Of these, 30 belong to one webtoon that begins every chapter with a banner. A front and back in one image is rare there.

## Decision

**When**

- The server creates thumbnails in the background after a scan adds or changes a file, at any time of day. Series and works are in the lists before their covers are ready.
- Only one background task on the whole server reads from the libraries at a time: a scan or a thumbnail. A waiting scan goes before the next thumbnail, so new files don't wait for covers. Pages that people read don't wait for either.

**What**

- The cover is the first page. A series has the cover of the first of its works, in the order of reading, that the profile can read. When that cover can't have a thumbnail, the next work gives its own.
- There are two sizes: `small` fits in 240 × 360 pixels and `large` in 480 × 720. The server only makes images smaller, never larger. Clients ask for a size by its name, so its dimensions can change later.
- A thumbnail keeps the proportions of the cover. The app fits it into its tiles.
- When a cover is more than twice as tall as it is wide, the server takes its top in the proportions 2:3.
- When a cover is wide, the next page is upright and `ComicInfo.xml` says that the comic is read from right to left, the server takes the left half, because the front is there. In other cases it keeps the whole cover, because a wrong guess would show the back.
- Thumbnails are JPEG with quality 80, whatever the format of the cover.
- Covers in JPEG, PNG, WebP, GIF and JPEG XL get thumbnails. AVIF doesn't for now.

**Memory**

- The server reads the dimensions and the kind of image first, and works out how much memory it needs, together with the file and making it smaller. It doesn't unpack a cover with over 40 million pixels or one that needs over 256 MB. For a progressive JPEG that means about 27 million pixels.
- The limits of the decoder are on too, in case the header is false.
- The server unpacks one cover at a time.
- Before it unpacks a cover, it saves which file that is. When it stops in the middle for the second time, it skips the file until the file changes. After the first time it tries again, because a power cut isn't the fault of the file.
- A comic without a thumbnail can still be read. The API says that it has no cover, and the administrator sees the reason in the list of files that need attention.

**Where**

- Thumbnails are in the folder from `BAYUN_CACHE_DIR` (ADR-0072). It can be deleted, and the server creates the thumbnails again.
- After a full scan, the server deletes thumbnails that no file uses.
- Lists give the address of each cover. The address changes when the cover changes, or when the sizes or other rules here change, so a client can keep the image for good. The server still checks whether the profile can read the comic.

**Dimensions of pages**

- When the server creates a thumbnail, it also reads the dimensions of the first four pages. It reads the rest in the background when someone first opens the comic (ADR-0070).

This replaces the sentence of ADR-0017 about creating thumbnails during the scan.

## Options considered

- Creating a thumbnail when a client first asks for it: no work in advance, but the first view of every shelf would be slow and wake the library disk.
- WebP: smaller files, but the library that we use writes it only without loss, and other encoders need a library in C.
- Any size on request: flexible, but a client could make the server create thousands of variants.
- Cropping every cover to one shape on the server: even tiles, but a change of the layout would mean creating everything again.
- A separate process for unpacking: a crash wouldn't stop the server, but it is harder to run and doesn't lower the memory. We can come back to it if the limits aren't enough.
- A faster library for making images smaller: about 40 ms less for each cover, at the cost of another dependency.
- AVIF: the decoder that works with our library is written in C. One of the 333 covers was in this format.

## Consequences

- Both sizes together take about 120 KB for each comic, so about 8 GB for 63,000 comics.
- The covers of a large library appear gradually, over a few hours on a spinning disk (an estimate).
- A server with 512 MB of memory should be enough. We will check it with the finished server.
- For a client, a cover that isn't ready and one that will never be look the same: there is no address.
