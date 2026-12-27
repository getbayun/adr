# ADR-0078: How the Mihon extension works

- Status: Proposed
- Date: 2026-12-27

## Context

ADR-0014 chooses a Mihon extension as the first client, and its trial shows that the extension is only for reading. Mihon knows a manga with a list of chapters, and Bayun has series, works, editions and renditions. Mihon also remembers the identifiers that the extension gives it, so changing them later would break people's libraries.

## Decision

**Base**

- The extension is a separate Android project in Kotlin, built against version 1.6.0 of the public library [tachiyomix](https://github.com/mihonapp/tachiyomix). It needs Mihon 0.20.1 or later.
- It uses only what Mihon provides at run time and brings no libraries of its own.
- License: MPL-2.0, like the other clients (ADR-0018). Dependencies follow the rules for the app (ADR-0016).

**What is what**

| Mihon | Bayun |
|---|---|
| manga | series |
| chapter | work: a volume, chapter or issue |
| pages | pages of the first edition that has them |

- Mihon remembers only the permanent IDs from ADR-0070, without the address of the server. The address can change, for example from a home network to a domain, and the library in Mihon stays.
- A chapter in Mihon has the title of the work. Works keep the order of the server.
- Only chapters and works with a number of an unknown unit give Mihon their number. A volume gives none. Otherwise volume 1 and chapter 1 of one series would look like the same chapter, and an outside tracker would hear that chapter 10 was read after volume 10.
- The list of series is the main list, and search uses the search of the server (ADR-0076). There is no list of the latest ones, because the API has no such order.

**Connecting**

- A person pastes the link from ADR-0012 in the settings of the extension. The first request exchanges the code for a token, once, also when many requests start together. Then the code is deleted.
- Until our app exists, a command on the server creates the link: `bayun admin pair <login> <address>`. It always limits the device to one profile (ADR-0032), and asks for the name of the profile when the account has more than one.
- The extension sends the token only to the server from the link.
- The token is kept outside the settings that Mihon puts in its backups. After restoring a backup on another phone, the person connects it again and can disconnect the old one.
- One extension connects to one server.

**Identity, never changed after the first release**

- Package `com.getbayun.mihon`, source name `Bayun`, language `all`, version 1 of the source.

**Quality**

- Talking to the server, pairing and turning answers into chapters are separate from Mihon, because its library has no working code outside the app. They are tested against a fake HTTP server. The thin rest is checked on a device.
- CI blocks a merge on ktlint, detekt, Android Lint, tests and the check of licenses. Warnings count as errors.

## Options considered

- Version 1.7 of the library: it has volumes, other titles and the direction of reading, but it isn't finished and no released Mihon supports it. We move when one does.
- An extension in a shared repository of extensions: ready tools and publishing, but its rules and code would decide how ours looks, and it also holds extensions for similar servers.
- Each edition as a separate chapter: all editions within reach, but every volume could appear several times.
- Login and password in the settings: no link needed, but the password would stay in Mihon.
- Creating the link only through the API: no new command, but it takes two requests written by hand.

## Consequences

- Mihon marks chapters as read only for itself. The server doesn't know about it.
- Without a number, volumes don't update outside trackers in Mihon.
- Works without a series, which are loose files in the main folder of a library without `Series` in their metadata, aren't visible in Mihon. The same goes for editions other than the first.
- Entries in the library of Mihon belong to one server. After connecting to a different one, they have to be removed, because its IDs mean something else.
- The person sets the direction of reading in Mihon.
- Publishing the extension and the key that signs it need a separate decision. Until then we install it by hand.
- To check on a device: covers and pages with the token, a server without HTTPS in a home network, a volume without a number, JPEG XL, a comic of several gigabytes, and a backup without the token.
