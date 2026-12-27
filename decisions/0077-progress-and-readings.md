# ADR-0077: How progress becomes a reading

- Status: Accepted
- Date: 2026-12-27

## Context

ADR-0009 says how to save the current place, and ADR-0041 that every pass through a comic is a separate reading in the history. Neither says when a reading starts and ends. A client only reports pages. When someone opens a finished comic again, it can be a new reading or a look at one page. History that was saved wrong can't be rebuilt later.

## Decision

**Place**

- A client sends the place and the time when the person was there. For comics the server works out the share itself: page 5 of 20 is 25%. With two pages on the screen, the client sends the later one.
- The latest time wins (ADR-0009). An older report doesn't move the place, and the answer always has the current one.
- A time up to 5 minutes ahead of the server counts as now, because clocks differ a little. A later one is rejected.

This changes two sentences of ADR-0009: times in the future were all rejected, and the share always came from the client.

**Read or not**

- Whether a comic is read is saved next to the place. The last page sets it, and going back doesn't clear it.
- A person can mark a comic as not read. This deletes the place and ends an open reading as unfinished. The history stays. An older report from another device doesn't bring the place back.

**A reading**

- A report starts a reading when the comic isn't read and no reading is open. Going back inside a reading changes only the place.
- Reaching the last page finishes the reading.
- A read comic is read again when the person goes back to the start, which is the first 10% and always at least the first page, and then gets past it to 25% or further. A look at one page adds no reading.
- The new reading starts at the last moment in the first 10%, not when it reaches 25%.
- A client can also start a new reading directly, for example with a button "Read again". It sends the time, and the place moves to the first page. An open reading ends as unfinished. Sending the same start twice changes nothing.
- During a new reading the comic is still read, and the number of readings grows only at the end.
- A late report of the last page, from a device that was offline, finishes the reading that was open at that time, but never one that started later. When the comic isn't read yet, its first reading then starts at the time of that report.

**Sessions**

- A client can send sessions with its own identifier, the times, and the places at the start and the end (ADR-0041).
- A session is saved with the profile and the comic. Its times show which reading it belongs to. This way the first evening of reading again isn't lost, although the new reading isn't known until 25%.
- Sessions never move the place and never start a reading.

**Deleting history**

- A person can delete one reading, together with its sessions. When it was the only finished one, the comic isn't read any more, because this is for correcting mistakes.
- A person can delete the whole history of a profile. Places stay, and read comics stay read.
- A profile with history turned off saves only the place and whether the comic is read. What was saved earlier stays until it is deleted.

**What the API sends**

- With a comic: the place, the share, whether it is read, how many times, and when it was last finished. Separately: the list of readings with dates.
- Only the profile sees it. An administrator doesn't, and a comic outside the profile's libraries gives 404 (ADR-0033).

## Options considered

- Only a button for reading again: exact, but a forgotten click means no entry, and Mihon may have no such button.
- Every return to the first page is a new reading: simple, but looking something up would count.
- The new reading starts at the first return: someone who looked at the first page in January and read the comic in March would get January.
- The client decides when a comic is finished: flexible, but every client would do it differently.

## Consequences

- 10% and 25% aren't measured. We can change them after some weeks of use, but readings that are saved stay as they are.
- Moving the slider from the start to beyond 25% counts as reading.
- Someone who stops before the last page, for example at the credits, has an unfinished comic until they mark it as read, which means sending the last page.
- A client that reports only finished chapters, as Mihon may do, can't show that a chapter was read again. It has to start a reading directly.
- A comic with one page can be read again only through a direct start.
- Series don't show how much of them is read yet. That comes with the app.
