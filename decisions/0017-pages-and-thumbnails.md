# ADR-0017: Pages and thumbnails

- Status: Accepted
- Date: 2026-12-26

## Context

Comic pages are in ZIP archives from untrusted sources. The reader needs them quickly.

## Decision

- We read a page from the ZIP and send the original, without unpacking to disk.
- The scanner determines the page order (natural sorting) and saves it in the manifest.
- The response has an `ETag` and a private cache.
- **Thumbnails** are created once, in the background, during the scan, when the file is being read anyway. They are stored permanently in a cache folder.
- The cache location is configured separately from libraries and the database, so it can be on an SSD. It can be deleted, and the server rebuilds it gradually.
- Browsing the catalogue reads only the database and the cache. It doesn't touch the library disk, so it doesn't wake it up.
- A thumbnail's address contains its version. The app keeps the thumbnail and doesn't ask again.
- We rewrite a thumbnail only after the cover or file changes.
- The rate of creating thumbnails and hashes on a spinning disk is limited.
- There are limits on the number of entries, unpacked size and image dimensions.

## Options considered

- Unpacking the whole library: fast reads at the cost of twice the space.
- Scaling pages on the fly: less transfer at the cost of CPU. A possible extension.

## Consequences

- Low disk and CPU use.
- The cache grows with the library. The administrator can see its size.
- Large scans strain a mobile connection until we add scaling.
