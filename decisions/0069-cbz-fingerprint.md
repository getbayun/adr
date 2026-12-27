# ADR-0069: A CBZ is recognised by its list of contents

- Status: Proposed
- Date: 2026-12-27

## Context

ADR-0008 recognises a moved file by the BLAKE3 hash of its whole content. The list of duplicates needs the same. Nothing else uses this hash.

Computing it means reading the whole library once. A manga library of 7 TB takes 10 to 14 hours at 150–200 MB/s from a spinning disk, and longer over a network. Until the server reaches a file, it can't recognise its move, and the comic looks new and without progress.

A ZIP archive ends with a list of its contents. For every entry it has the name, the size and the CRC-32 checksum of the unpacked data. The scanner reads this list anyway to find the pages. In a generated CBZ of 8.4 GB with 1,144 pages, this took reading 73 KB.

## Decision

This changes rule 3 of ADR-0008 for CBZ. Its other rules stay.

- The **fingerprint** of a CBZ is a BLAKE3 hash of the names, unpacked sizes and CRC-32 checksums of all entries, in the order of the list. That includes `ComicInfo.xml` and anything else in the archive.
- The scanner computes it when it opens a new or changed file. The whole file isn't read.
- Rule 3 becomes: a new path, and the same size and fingerprint as a file marked as missing: the file was moved.
- Two files with the same size and fingerprint are duplicates.
- The database saves the fingerprint together with its kind and version, such as `zip1:…`. Only fingerprints of the same kind are compared.
- A file whose list can't be read has no fingerprint. After a move it is a new file.
- Each other format gets its own decision before its stage. PDF and audio have no such list.

## Options considered

- The hash of the whole file: the strongest, but it costs hours of reading and leaves moves unrecognised until then.
- A hash of the beginning, middle and end of the file: works for every format, but needs extra reads and says nothing about the rest of the file.
- The size and name only: free, but a renamed file wouldn't be recognised, and different files could be confused.
- The fingerprint first, and the hash of the whole file later: twice the code, and nothing would use the second one.

## Consequences

- A moved file is recognised from the first scan on.
- A chance match of two different comics is practically impossible. Someone could forge one on purpose, but the only effect is progress attached to the wrong comic, because the server doesn't change or delete files in a library.
- A scan doesn't notice damage in the middle of a file. The hash of the whole file didn't either, because it was computed once and never compared. The checksum of a page is checked when the page is read.
- As before, a file that was moved and also had its metadata edited isn't recognised.
