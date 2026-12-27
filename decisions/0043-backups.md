# ADR-0043: Backups

- Status: Proposed
- Date: 2026-12-27

## Context

Need 11. User files can be scanned again, but progress, history, accounts and manual corrections can't. A copy of the file of a live database can be damaged, because the newest changes are in a second file.

## Decision

**Making a copy**

- The server copies the database once a day without stopping, and keeps the last 7 copies. It copies when the newest daily one is a day old, also right after a start, so a computer that is off at night gets its copies too. It doesn't wait for a scan. After a failure it tries again in an hour.
- Before an update changes the database, the server makes one more copy. It keeps the last 3 of these, separately from the daily ones. When this copy fails, the server doesn't start and the database stays as it was. A new database needs no copy.
- `bayun backup create` makes a copy at any time, also while the server works. These copies are never deleted by the server.
- SQLite makes the copy with `VACUUM INTO`. The copy is a single complete file.
- Every copy is written under a temporary name, saved to the disk, opened and checked. Only a good one gets its final name. A failed copy never removes an older one.

**Where**

- Copies go to `BAYUN_BACKUP_DIR`, which is `backups` in the data folder by default. A copy on the same disk doesn't help when that disk fails, so the documentation recommends a folder on another one. The server creates only the default folder. When another one is missing, that is an error, because it can mean a disk that isn't connected.
- The name says when and why, such as `bayun-2026-12-27T021500Z-daily.db`.
- Only the user of the server can read the files, where the system allows it.

**What is in it**

- Everything from the database: libraries, series, corrections, accounts, progress and history. Passwords and tokens are there only as hashes.
- No comics, no thumbnails and no key from ADR-0029. The documentation and later the interface say so plainly.

**Restoring**

- `bayun backup list` shows the copies, and `bayun backup restore <name>` restores one while the server is stopped. It refuses when the server works. In Docker this is a one-time container with the same folders.
- The copy is checked first: whether it is whole, comes from Bayun, and isn't from a newer version than the program.
- The replaced database stays in the data folder under another name, also when it is damaged. The server never deletes it.
- An older copy is updated at the next start, as with any update.

**Seeing it**

- Daily copies are in the list of jobs (ADR-0073), with the reason when one failed.

This adds the variable `BAYUN_BACKUP_DIR` and the `bayun backup` commands to ADR-0072.

## Options considered

- Users copying the database file: risks a damaged copy of a live database.
- The backup interface of SQLite: it copies page by page and starts again after a write from another connection. `VACUUM INTO` needs one command, and the copy has no unused space.
- A fixed hour, such as 3:00: predictable, but a computer that is off then never gets a copy.
- Restoring through the API: convenient, but it replaces the database that checks who is asking. It also wouldn't work when the server can't start, which is when it is needed most.
- Settings for how often and how many: they come with the screen for settings, if someone needs them.
- Compressed copies: smaller, but they need one more tool to open.

## Consequences

- In a trial on a laptop with an SSD, copying a database of 100 MB took 3 seconds, checking it took 2, and a write waited 24 ms at most. A spinning disk will be slower.
- All copies together take about ten times the space of the database. For the largest known collection, with 63,000 files, that is a few gigabytes by estimate.
- Work done after the copy is lost when it is restored. A device disconnected or a password changed since then goes back to the old state, so it has to be done again.
- Deleted data stays in the copies: about a week in the daily ones, longer in the others. Restoring also brings back deleted history and accounts.
- IDs given after the copy can be used again (ADR-0070).
- An older version of the server can't open a database that a newer one updated. Going back needs the copy made before that update.
