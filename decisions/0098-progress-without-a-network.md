# ADR-0098: The app's database and progress without a network

- Status: Accepted
- Date: 2026-12-29

## Context

ADR-0077 says how the server treats a report that comes late: the latest time wins, and a late report of the last page still finishes the right reading. The app already keeps reports that it couldn't send and tries again, but only in memory. When the app closes without a network, they are lost.

Downloads (ADR-0097) need a list that survives too.

## Decision

**The database**

- The app for a device has a small SQLite database, through `drift` (ADR-0080). It holds the downloads, the queue of them, and what waits for the server. Tokens stay in the secure storage.
- It isn't a copy of the library. It knows only about what is downloaded.
- The web app has no such database. There, reports wait in memory as today.
- Every entry belongs to a server and a profile.

**Progress**

- Every place, finished comic and session goes to the database first and to the server after that. It leaves the database when the server has accepted it.
- The times are those of the reading, not of the sending.
- Of the places in one comic only the latest waits. Reports of the last page and sessions all stay, in their order.
- The app sends when the network returns, when it opens, and in the background when the system allows it.
- Opening a downloaded comic starts at the later of two places: the one on the device and the one from the server, if there is a network.
- When the server refuses one report for good, for example because the comic is gone, the app drops that one and sends the rest. When the token doesn't work any more, everything waits until the person signs in again to the same account.
- Before signing out, the app sends what waits. When it can't, it says what would be lost and asks.

**What the person sees**

- When something waits for longer than a minute, the app says so. Shorter waits are normal while reading and show nothing.
- A volume with progress that waits has a small cloud icon next to its page. The screen of its series and "Downloads" say in one sentence that the progress is saved on this device and goes to the server once it can be reached.
- When only settings of the reader wait, the sentence is about the settings, and no volume has the icon.
- The icon has a text for screen readers. Everything disappears by itself after sending, and nothing asks the person to act.

**A clock that is wrong**

- The server refuses a time that is more than 5 minutes ahead. The app compares its clock with the `Date` of the server's answers, and corrects the times that wait by that difference before sending.

**Without a network**

- The app opens without waiting for the server. The library then says that there is no connection and leads to "Downloads".
- Settings of the reader and of the series that are already on the device work as usual. A change made without a network waits in the same queue.

## Options considered

- **The whole library on the device:** browsing without a network, but it is a second copy of the catalogue that has to follow every change. It can come later on top of this.
- **`shared_preferences` for the queue:** no database, but every change writes the whole file, and a crash in the middle can lose all of it.
- **Asking the person which place is right:** ADR-0077 already answers that with the time.

## Consequences

- Reading for a week without a network keeps every session, and the history on the server is complete afterwards.
- `drift` generates code, and the database needs its own migrations with tests.
- The same comic read on two devices without a network ends at the place with the later time. Both histories stay.
- A person who removes the app before it sends loses what waited. The app can't prevent that.
