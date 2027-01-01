# ADR-0101: Downloads that a person starts go through purr

- Status: Accepted
- Date: 2027-01-01

## Context

ADR-0097 asks for one notification for the whole queue, as a Live Update with Pause and Cancel. ADR-0080 chooses `background_downloader`, and the first version of the queue uses it. Two things turned out to be out of reach with it:

- **The notification belongs to the package.** Every page is a task of its own. Android wants a notification from every task that a person started, and the package sets its own, again for each page. It has no Live Update, and its author declined one. If we showed ours in the same place, the two would replace each other all the time.
- **Android reported that the app doesn't respond**, on 2026-12-30 and 2027-01-01. Every task has 10 seconds to show its notification. In the log about 7 tasks started each second, but only about 3 notifications went out, so the later ones were too late.

So we made a small package of our own, [purr](https://github.com/getbayun/purr). It runs one task with one notification, and the Dart code of the app does the downloading inside it. It knows nothing about Bayun, so others can use it too.

We tried it on a tablet with Android 17 and HyperOS 4, with a small app and 200 made-up pages of 1 MB:

| Trial | Result |
|---|---|
| App closed | All pages came. The system ended the app, and the task started again by itself |
| App closed, Wi-Fi off for 20 seconds | The task stopped, and went on about 1 second after the network was back |
| App closed, screen off, about 1.3 MB/s | All pages came, with at most 2.8 seconds between two pages |
| App closed, screen off for 9 minutes, about 0.35 MB/s | All pages came, and the system didn't freeze the app |
| Notification swiped away 36 times | It stayed away 35 times. Once it came back, and its numbers went on |
| Over Wi-Fi, 3 pages at the same time | 17.2 s, as fast as the network |

These are single runs on one tablet that was charging. They show that this way works there, not how it behaves on every phone.

## Decision

This changes ADR-0080 and ADR-0097 in the points below. The rest of them stays.

**Which way a download goes**

| What | How |
|---|---|
| Started by a person, Android 14 and newer | `purr` |
| Started by a person, older Android | `background_downloader`, as today |
| Looking for new chapters in the background, and downloading them | `background_downloader`, as today |

- Android lets a task of the first kind start only while the app is on the screen. That is why new chapters need the other way.
- Both take their files from the same queue in the app's database. Only one of them downloads at a time. When someone starts a download while the background work is running, that work stops and `purr` takes over.

**How pages come through `purr`**

- Our Dart code asks for the pages, as many at the same time as the settings say, and saves each under another name until it is whole.
- It reads the token from the secure storage when it starts. The token isn't given to the task and isn't saved with it.
- It checks the free space, tries a page three times, and keeps the order of ADR-0099: thumbnails after the pages.
- Every start goes on from the files that are already there, because Android can stop the task at any time.

**What a person sees**

- The notification of ADR-0097: the title, a text such as "12 of 40 pages", a progress bar, a short text in the status bar, Pause and Cancel. Pause stops the whole queue. Cancel removes the volume that is being downloaded, and the queue goes on with the next one.
- A notification that someone swiped away stays away while the task runs. It comes back when Android starts the task again, for example after a lost network, because Android asks for one at every start. ADR-0097 said that it never comes back for that download.

**The package**

- `purr` has the license Apache-2.0, which ADR-0016 allows. Its repository has no decision records. What it means for Bayun is decided here.
- Bayun uses a released version from pub.dev. Until the first release, early versions of the app (ADR-0094) may use one exact commit.

## Options considered

- **Ask the author of `background_downloader` for a way to show our own notification:** the least code, but it depends on someone else's plans, and the limit of 10 seconds for every page would stay.
- **Our own version of `background_downloader`:** everything in one place, but we would have to follow every change of a large package.
- **Hand out pages to `background_downloader` more slowly:** it avoids the message about the app not responding, but downloads would be slower, and there is still no Live Update.
- **`flutter_local_notifications` for the Live Update:** it can draw one, but the notification of the task would stay next to it.
- **One package for everything, also for new chapters:** simpler in the app, but `purr` would need a second kind of task. It can come later.

## Consequences

- A notification that says what is being downloaded, and buttons that the app hears directly. Today it has to guess whether someone pressed Pause or the system stopped the task.
- The app doesn't need a notification for every page, so the message about not responding shouldn't come back for downloads that a person starts.
- Two ways of downloading mean two sets of tests. When `purr` covers older Androids and background work, `background_downloader` can go.
- Trying again, free space and unfinished files are now our code.
- We keep one more package up to date. It is small, and a new Android can change its rules for such tasks.
- To check before the release: the phone, running on battery, mobile data with "only over Wi-Fi" on, a restart of the device, and signing out during a download.
- On iOS a similar task exists from iOS 26. We come back to it when there is a device to test on.
- Sources: <https://developer.android.com/develop/background-work/background-tasks/uidt>, <https://developer.android.com/develop/ui/views/notifications/live-update>, <https://github.com/781flyingdutchman/background_downloader/issues/703>
