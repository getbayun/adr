# ADR-0102: The app keeps covers on the device

- Status: Accepted
- Date: 2027-01-01

## Context

On a slower connection the covers in the Android app load again after going back or changing the place. The app keeps them only in memory:

- Flutter keeps up to 100 MB of decoded images, and covers share that with the pages in the reader. A cover takes about 1.2 MB there (the average of 342 covers on our test server), so about 80 fit. Pages are much larger and push them out.
- A place that isn't on the screen doesn't hold its covers. When it comes back, every cover that fell out of memory is downloaded again. In a test with one cover that was hidden and shown three times, it was downloaded once while it stayed in memory, and four times when it didn't.
- After the app is closed, nothing is left.

A cover has about 91 kB as a file, so a screen with 12 of them means about 1.1 MB each time.

The server already does its part. It makes a cover once (ADR-0074), its address changes together with the picture, and the answer may be kept for a year. A browser does that, so the web app doesn't have this problem.

## Decision

**What is kept**

- The app for a device saves every cover that it downloads from the server, as the file that came. The next time it reads the file and doesn't ask the server, because another picture has another address.
- Only covers. Pages and their thumbnails are saved only with a download (ADR-0097), and the cover of a download stays with it.
- The web app leaves this to the browser.

**Where, and how much**

- In the cache folder of the app. Other apps don't see it, it isn't part of a backup, and the system may empty it when it needs space. A missing or broken file is downloaded again.
- Up to 200 MB, which is more than 2,000 covers. Above that, the ones that weren't shown for the longest time go first. There is no setting for it.
- When a cover can't be saved, for example on a full disk, it is shown anyway.

**Profiles and servers**

- All profiles on the device share the files, so a cover that two of them see is there once. The files don't show anyone more than before: the app shows only the covers that the server lists for the chosen profile. Changing the profile deletes nothing.
- The app is connected to one server at a time. The name of a file comes from the whole address, with the server, so covers of two servers can't be mixed up.
- All covers are deleted when the connection ends: after signing out, and also when the server no longer accepts this device.

## Options considered

- **More memory for images:** one line, but it takes memory from other apps, and everything is still gone after the app is closed.
- **Smaller covers:** the server has a size of 240 × 360 too. More of them would fit in memory, but they would be blurred on a dense screen, and they would still be downloaded again.
- **The package `cached_network_image` or `flutter_cache_manager`:** ready, but it brings a database of its own for what a folder with files can do, and requests with the token have to go through our client anyway.
- **A folder for each profile:** nothing to explain about sharing, but the same covers would be downloaded and saved several times.
- **A setting for the limit:** one more thing to choose, for files that the system can delete by itself.

## Consequences

- Going back, changing the place and opening the app again use no network for covers that were already seen.
- The app takes up to 200 MB more. Android shows that as cache, and a person can clear it in the system settings without losing anything.
- Someone with full access to the device could find covers of every profile that used it, until the connection ends.
- The lists themselves still come from the server each time.
