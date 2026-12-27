# ADR-0073: Scan queue, quiet hours and the list of jobs

- Status: Accepted
- Date: 2026-12-27

## Context

ADR-0042 decides what starts a scan: a change in a folder, the time since the last full scan, or a person. The server now runs scans for all libraries at once, usually on a small computer with a hard disk, which is slow at reading in several places at the same time. People click "Scan" more than once, and some want the regular reading of the whole disk to happen at night.

An administrator also wants to see in one place what the server is doing, what it did and what comes next. Thumbnails and backups will soon work in the background too.

A **full scan** checks the whole library without relying on notifications from the system.

## Decision

**Queue**

- Scans run on the server in the background. Closing the app or losing the connection doesn't stop them.
- One scan runs at a time on the whole server. The others wait in the order they came.
- At most one full scan of each library waits. Asking again joins the one that waits. It never joins the one that is running, because that one could already have passed the folder that changed.
- The queue itself is only in memory. After a restart, every library gets a full scan anyway.

**When a full scan starts**

- When the server starts and when a library is added or gets another folder, at any time of day. Such a scan doesn't open archives that are the same as before.
- When an administrator asks for it, at any time of day.
- When the interval of the library has passed since the last full scan started. It is a day by default and can be from a minute to a year.
- After a failed scan, with longer and longer breaks, at any time of day.

**Quiet hours**

- A library can have quiet hours, such as 02:00 to 06:00. A full scan that is due because of the interval then waits for them. There are none by default.
- They limit only that scan. New files found by watching are scanned and added at any time.
- They can pass midnight. They are in the time zone of the server, which the API shows, so that a wrong one is easy to notice.
- They say when a scan can start. One that has started, or waits in the queue, isn't stopped when they end.

**List of jobs**

- A **job** is one piece of work in the background. For now it is a scan. Thumbnails and backups join the list in their own steps, with the same shape.
- The API gives administrators one list of jobs. A job is running, waiting, planned or finished, and the list can be narrowed to one of them or to the jobs that need attention.
- Every job has a kind, a library if it belongs to one, and the moments when it started and ended, as far as they are known. A planned job has the moment when it should start.
- A running scan says how many files it has checked. A finished one says whether it succeeded, how many files were added, changed, moved, returned or missing, and how many need attention.
- Finished jobs are in a small table, so they survive a restart. The last 100 of each library stay, and the last 100 that belong to no library. A scan of one folder is saved only when it changed something, failed or found a problem.
- A job interrupted by a restart isn't saved, because the scan after the restart does its work.

**Files that need attention**

- Each library has a list of files that need attention and why. It shows the present state, not the state after one job.
- It is in the database, because a later scan doesn't open an unchanged file and so can't find out again that it is damaged. A file leaves the list when a scan finds it repaired or gone.

## Options considered

- One scan for each library at the same time: faster on separate disks, but slower on one shared disk, and the server doesn't know which is the case.
- A new scan for every click: simple, but five clicks read the disk five times.
- Joining the running scan: fewer scans, but a new file could be left out although the person asked after adding it.
- The start scan waits for quiet hours: less work during the day, but files added while the server was off would show up only at night.
- A `cron` expression: more flexible, but hard to write by hand, and an interval with quiet hours covers the known needs.
- The waiting scans in the database too: they would survive a restart, but the scan after it makes them out of date at once.
- Everything only in memory: no new tables, but the history and the damaged files would be forgotten with every restart.
- A separate state for each library instead of one list: simpler for scans alone, but thumbnails and backups would each need their own place.

## Consequences

- The first scan of a large library delays scans of the others, including new files in them.
- With quiet hours, a full scan can come up to a day later than the interval says. On a network share without notifications, new files wait for it too, unless someone starts a scan.
- Quiet hours shorter than an hour can be skipped on the day when the clock moves forward.
- In Docker the time zone is UTC until someone sets it. The documentation has to say so.
- The history isn't a full log. Details of older work are only in the log of the server.
- How the list looks is decided with the app in stage 4.
- Adds to ADR-0042, doesn't replace it.
