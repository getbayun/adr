# ADR-0044: Reader settings

- Status: Proposed
- Date: 2026-12-26, rewritten 2026-12-29

## Context

Need 4: manga, comics and webtoons need different settings, also depending on the device.

A comic rarely says how to read it. In a sample of 334 files none had the reading direction in its metadata. The shape of the pages doesn't help either: a webtoon can be cut into pieces that look like ordinary pages.

There are two kinds of settings. The direction belongs to the comic and is the same on every device. Two pages next to each other belong to the screen: they suit a tablet, not a phone.

## Decision

**Settings of the comic, saved on the server for the profile**

- The **mode**: pages from left to right, pages from right to left, or a vertical strip.
- Whether the first page stands alone when there are two pages on the screen.
- We take the first value that exists: from the series, from the library, from the metadata of the file, and at the end pages from left to right. A comic without a series has its own value in place of the one from the series.
- A person changes them in the settings of the reader. A change applies to the current series. "Set for the whole library" changes the library for this profile, and "Use the settings of the library" removes the value of the series.
- The settings say where the current value comes from.

**Settings of the screen, saved on the device for the profile**

- Two pages next to each other: automatic, never.
- Animation of the page turn: on, off.
- Background: dark, light, automatic.
- Zooming out below the size of the screen: allowed, not allowed.
- The side of the slider in a strip: left, right.

**In the API**

- An answer about a rendition contains the settings that apply to it and where each comes from, so opening a comic needs no other request.
- A series, a library and a comic without a series each have an address for the settings of the profile, to save and to remove them.

## Options considered

- **Every setting on every level, also separately for each device:** the first version of this decision. It allows everything, but with that many places nobody knows why a comic opens the way it does.
- **All settings on the server:** the same everywhere, but a phone and a tablet would keep changing each other.
- **All settings on the device:** no work on the server, but the direction has to be set again on every device and after every new installation.
- **Recognising a strip by the shape of the pages:** works only for strips that aren't cut.
- **Named sets of settings:** flexible, but harder to understand.
- **Global settings only:** they don't meet the need.

## Consequences

- A library that mixes manga and comics needs a setting for some of its series.
- A new device starts with the default settings of the screen.
- Other clients, such as Mihon, keep their own settings.
- An e-ink mode can later be one more set of values on the device.
