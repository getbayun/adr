# ADR-0097: Downloads in the app

- Status: Accepted
- Date: 2026-12-29

## Context

People read on a train or a plane, where there is no network. ADR-0031 gives downloads their own place in the app, ADR-0019 says that reading offline is written in Dart, and ADR-0080 chooses the package `background_downloader`. This decision says what is downloaded, where it lives, when it goes away, and what a person sees meanwhile. ADR-0098 covers the database on the device and the progress.

Android decides what an app may do in the background:

- A download that a person starts can run as long as it needs, if a notification shows it (from Android 14). It has to start while the app is on the screen.
- Other work gets at most a few minutes at a time, at a moment that the system chooses.
- From Android 16 a notification can become a Live Update: it stays at the top, also on the lock screen, and has a short text in the status bar. It is meant for something that a person started and wants to follow. The documentation doesn't mention downloads, and a phone maker can add its own conditions.

We tried this on a tablet with Android 17 and HyperOS 4, with a small app and 200 made-up pages of 1 MB, sent from a laptop over a cable:

| Pages at the same time | 200 pages |
|---|---|
| 1 | 15.7 s |
| 3 | 8.6 s |
| 5 | 10.5 s |
| 10 | 11.7 s |

These are single runs without a real server, so they show what the package itself costs. Handing over 200 pages takes from 3 to 12 seconds of that, and more than 3 at once gave nothing. The download went on after the app left the screen. The Live Update showed up in the status bar and at the top of the notifications.

## Decision

**Where**

- Only the app for a device downloads. The web app has no downloads and no button that saves a file.
- The app never changes, moves or deletes a file on the server. Every deletion here means the copy on the device. For downloading, the app only reads from the server.

**What is downloaded**

- A volume or a chapter is downloaded page by page, through the same address as in the reader and with the same list of formats (ADR-0095). A page in JPEG XL then comes as a JPEG here too.
- With the pages come the cover, the small images for the grid, and what the reader needs to know: the title, the numbers, the sizes of the pages and the reading direction.
- A volume is ready when all of it is there. The reader opens it from the device then, also when there is a network.
- After a break only the missing pages are downloaded.
- PDF and EPUB will be one file each (ADR-0023), in the same list and the same queue.

**Where it lives**

- In the private folder of the app, which other apps and the gallery don't see. It isn't part of a backup, and it goes away with the app.
- Every profile has its own list. Two profiles that download the same volume share its files, which stay until neither needs them.
- Signing out deletes the downloads of that account, after a question.
- The token isn't saved with the queue. A page gets it from the secure storage at the moment it starts.

**Settings, for this device**

| Setting | Choices | At the start |
|---|---|---|
| Only over Wi-Fi | on, off | on |
| Pages at the same time | 1, 2, 3, 5, 10 | 3 |
| Download new chapters | off, 3, 5, 10, all | off |
| Download while reading | off, or the next 2, 3, 5, 10 | off |
| Delete after reading | off, the last one, the second to last, the third, fourth or fifth back | off |

- "Chapter" here also means a volume, whatever the series is made of.
- **Download new chapters** covers the series that someone in this profile is reading. The app looks for new ones when it opens and about every 6 hours in the background. The system can move that, so a new chapter doesn't come at once. The number is how many come from one series at one time, in the order of reading. New means that the server added it since the last look, also when it is an old volume.
- **Download while reading** adds the next unread ones when a chapter is opened.
- **Delete after reading** counts back from the one that was just finished. "The last one" deletes it when it is closed. The rule covers everything downloaded, also by hand. It never deletes what is open, what isn't read, or what has progress that the server doesn't know yet.

**When a phone stops the app in the background**

- Under "Download new chapters" the settings say when the app last looked for them. "Nothing comes by itself?" next to it opens a short help.
- The help says what happens, and has two buttons. One opens the system page of our app, where the battery settings are and, on some phones, starting by itself. The other opens the page of <https://dontkillmyapp.com> for the maker of the device, or its general page.
- When the app hasn't looked for new chapters for two days, although it was on, the settings show this help without being asked.
- The app doesn't ask Android to free it from saving battery. The person decides about that in the system settings.

**Space**

- There is no limit to set. The place "Downloads" shows how much everything takes and how much is free.
- When less than 500 MB would be left, the queue stops and says why. Nothing is deleted to make room.

**What a person sees**

- "Downloads" shows the queue at the top: what is being downloaded, the page it has reached, and what waits. Each one can be cancelled, moved to the front or tried again. Ready volumes are below, by series, with their size.
- **Pause covers the whole queue**, of every profile on the device. The button in the app and the one in the notification do the same, and a single volume has no pause of its own. While the queue is paused nothing is downloaded: whatever comes to it waits too, also a new chapter, something added by hand or tried again. Only Resume starts it. The pause stays when the app or the device starts again.
- When someone adds a volume to a paused queue, a short message says that downloads are paused and has a button Resume.
- A cover and a row of a volume have a mark: waits, being downloaded, ready.
- **Started by hand:** a Live Update with the title, a progress bar and a text such as "12/20" in the status bar. The buttons are Pause and Cancel. When someone swipes it away, it doesn't come back for that download.
- **Started by the app:** a quiet notification with a progress bar, without a sound and without the text in the status bar.
- On an older Android, or when the phone doesn't allow Live Updates, both are an ordinary notification with a progress bar.
- The app asks for the permission to show notifications at the first download. Without it, downloads work and the progress is only in the app.
- One notification covers the whole queue, not one for each volume.
- When something fails, the app tries three times, then says so in the queue and goes on with the next one.

**When something changes on the server**

- When a file gets a new content, its copy is marked as older and can still be read. The app downloads it again when it next may.
- When a file disappears from the server, the copy stays until the person deletes it.

## Options considered

- **The whole CBZ:** one request and one file. But the app would have to unpack it, a page in JPEG XL would stay in a format that Flutter can't show, and a broken download would wait for the server to send parts of a file.
- **A package with ready pages, made by the server:** one request for a volume, but the server would keep converting pages while someone waits, and it is new code on both sides. It stays as a way out if single pages turn out to be slow.
- **Downloads in the browser:** a folder on the disk works only in some browsers, the hidden storage of a page can disappear, and both need a service worker, which ADR-0091 rejected.
- **A limit of space:** one more thing to set, and the settings for deleting do the same better.
- **Our own instructions for every phone maker:** in the person's language, but they change with every version of a system, and we don't have the devices to check them.
- **Asking to be free from saving battery with one tap:** the quickest for the person, but Google Play allows it only to a few kinds of apps, and fetching new chapters isn't one of them.
- **A Live Update for all downloads:** Android asks to keep it for what a person started, and something that the app does by itself would cover the screen for no reason.
- **A pause for each volume:** someone could stop one and let the rest go on. But then new chapters start although the person has just pressed Pause, and the queue needs two kinds of pause to explain that. To read something else first, one can move it to the front.
- **Every series for new chapters:** a large library would fill the device in one night.

## Consequences

- Reading works without a network, and the reader doesn't need a second way of working.
- A volume means about 200 small requests. The server already limits how many pages it converts at once.
- `background_downloader` can show a group notification, but not a Live Update. We need a small piece of our own code for Android.
- Nobody promises when Android looks for new chapters. Some makers stop apps in the background more than Android does. The help shows a way, but can't change that for the person.
- dontkillmyapp.com is only in English. On 2026-12-30 its page for Xiaomi described MIUI up to version 14 and didn't mention HyperOS, so names of settings can differ. The site learns only that someone opened it from their browser.
- On iOS the Live Update would be a Live Activity. We come back to it when there is a device to test on.
- To check on a phone and a tablet: a download with the app closed and after a restart of the device, a change from Wi-Fi to mobile data, a full disk, a swiped notification, and signing out during a download.
- Sources: <https://developer.android.com/develop/ui/compose/notifications/live-update>, <https://developer.android.com/develop/background-work/background-tasks/uidt>, <https://developer.android.com/training/monitoring-device-state/doze-standby>, <https://dontkillmyapp.com/xiaomi>, <https://pub.dev/packages/background_downloader>
