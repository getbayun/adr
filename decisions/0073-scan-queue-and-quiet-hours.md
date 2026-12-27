# ADR-0073: Scan queue and quiet hours

- Status: Accepted
- Date: 2026-12-27

## Context

ADR-0042 decides what starts a scan: a change in a folder, the time since the last full scan, or a person. The server now runs scans for all libraries at once, usually on a small computer with a hard disk, which is slow at reading in several places at the same time. People click "Scan" more than once, and some want the regular reading of the whole disk to happen at night.

A **full scan** checks the whole library without relying on notifications from the system.

## Decision

**Queue**

- Scans run on the server in the background. Closing the app or losing the connection doesn't stop them.
- One scan runs at a time on the whole server. The others wait in the order they came.
- At most one full scan of each library waits. Asking again joins the one that waits. It never joins the one that is running, because that one could already have passed the folder that changed.
- The queue is only in memory. After a restart, every library gets a full scan anyway.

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

**What the API shows to an administrator**

- For each library: whether a scan waits or runs, how many files the running one has checked, and when the last full scan ended and with what result.
- The files that need attention and why. A scan of one folder updates only the problems in that folder.
- All of it is in memory, and the full scan after a restart fills it again.

## Options considered

- One scan for each library at the same time: faster on separate disks, but slower on one shared disk, and the server doesn't know which is the case.
- A new scan for every click: simple, but five clicks read the disk five times.
- Joining the running scan: fewer scans, but a new file could be left out although the person asked after adding it.
- The start scan waits for quiet hours: less work during the day, but files added while the server was off would show up only at night.
- A `cron` expression: more flexible, but hard to write by hand, and an interval with quiet hours covers the known needs.
- The queue and results in the database: they would survive a restart, but the start scan makes them out of date at once.

## Consequences

- The first scan of a large library delays scans of the others, including new files in them.
- With quiet hours, a full scan can come up to a day later than the interval says. On a network share without notifications, new files wait for it too, unless someone starts a scan.
- Quiet hours shorter than an hour can be skipped on the day when the clock moves forward.
- In Docker the time zone is UTC until someone sets it. The documentation has to say so.
- Adds to ADR-0042, doesn't replace it.
