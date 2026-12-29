# ADR-0090: The comic reader

- Status: Accepted
- Date: 2026-12-29

## Context

The app shows comics but can't open them yet. The reader has to work for manga, comics and webtoons, on a phone, a tablet and in a browser, with touch, a mouse, a keyboard and a screen reader (ADR-0063). ADR-0044 says which settings it has and where they are saved.

## Decision

**Pages**

- On a tall screen there is one page. On a wide one there are two, each as high as the screen fits.
- The first page and every page that is wider than high stand alone. Pages after a wide one form new pairs. A page left without a pair stands alone.
- From right to left, the earlier page of a pair is on the right.
- The server may not know the size of a page yet (ADR-0070). The app then takes it from the image and arranges the pages again, without leaving the current one.

**A vertical strip**

- Pages follow each other without gaps, as wide as the screen, but not wider than a comfortable width on a large one.

**Moving**

- A tap on the left or right third of the screen turns the page in that direction, and so does a swipe. From right to left, the left side leads forward.
- In a strip a tap moves by a little less than a screen: left third back, right third forward.
- A tap in the middle shows and hides the menu.
- Two fingers zoom in, and so does a double tap in the middle. On the sides it only turns two pages, because a turn there would otherwise wait for a second tap. A setting stops a page from getting smaller than the screen.
- Keys: the left and right arrows work like the sides of the screen, the arrow down leads forward and the arrow up back, Space and Page Down lead forward, Page Up back, Home and End to the ends, Enter shows the menu, and Escape hides it or closes the reader.
- Every move works without an animation and without scrolling by hand. An e-ink screen needs that.

**Menu**

- At the top there are the way back, the title and the settings. The page number is always there as text.
- The slider of pages is at the bottom and follows the direction of reading: from right to left, its start is on the right. In a strip it is vertical, at the left or right edge.
- Thumbnails of pages lead to any page.
- The menu is dark in both themes (ADR-0030).
- A screen reader gets the number of the page and buttons for the next and the previous one. It doesn't have to find the invisible sides of the screen.

**Background**

- Around a page there is a dark or a light background, or an automatic one. Dark is the default. This changes ADR-0030, where only dark was possible.
- The automatic one takes the colour along the edge of the page next to the empty space. With two pages, each side takes it from its own page. An edge without one main colour gets a dark background.

**The end of a comic**

- After the last page there is a screen with the cover and the title of the next work, chosen as in ADR-0086. One more move forward opens it. Without a next work it leads back to the series.

**Loading and progress**

- The app loads a few next pages and the previous one in advance. It decodes an image to the size it needs, because a large page takes tens of megabytes of memory at full size.
- It sends the place after a short pause in turning pages, and when the reader closes or the app goes to the background. In a strip the place is the page in the middle of the screen, and the end of the strip is the last page.
- It sends a session at the end of reading (ADR-0077). A break longer than 5 minutes ends a session, and so does leaving the app, because the system may close it at any time.
- When the server can't be reached, the reader keeps the last place and tries again. Reading without a connection comes in the next step.

**Other formats later**

- The reader has two parts. The outer one is the same for every format: the menu, the taps and keys, the slider, the end of a volume, the progress and the sessions. The inner one shows the content.
- Now there is one inner part, for fixed pages. It gets pages with a size and an image, and it doesn't know that they come from a CBZ, so a PDF can use it too.
- Text that flows, such as EPUB, will get its own inner part. It has no fixed page numbers, so the outer part takes the text for the place from the inner one, such as "Page 3 of 190" or "Chapter 4, 38%".

## Options considered

- **One reader for each format:** simpler at the start, but the menu, the gestures and the progress would be written three times and would drift apart.

- **One page as wide as a wide screen, scrolled down:** larger text, but every page needs scrolling. The owner chose two pages.
- **Two pages without looking at wide ones:** simpler, but drawings across two pages would be cut or would shift the pairs.
- **A tap anywhere leads forward:** quick with one hand, but there is no way back without the menu.
- **Opening the next volume at once:** fewer taps, but it is easy to start a volume by mistake, and that changes the progress.
- **A package for zooming:** `photo_view` hasn't had a new version since April 2024. Flutter has enough for it.

## Consequences

- Pairs are wrong when a scan lacks a page or has an extra one. The setting for the first page moves them by one, up to the next wide page.
- The automatic background needs a look at the pixels of every page. We measure it on a phone.
- We can't describe the pictures to a screen reader (ADR-0063).
- Pages in JPEG XL need the conversion from ADR-0075.
