# ADR-0087: Fonts for other scripts in a browser

- Status: Accepted
- Date: 2026-12-28

## Context

The app brings its own font, Sofia Sans, which has no Japanese, Chinese or Korean letters. On a phone the system adds them. In a browser Flutter draws text itself and asks Google for the missing letters. Our security policy stops that (ADR-0084), so such a title shows as boxes.

Flutter takes these letters from a list of 727 small files of the Noto fonts, and downloads only those that the text on the screen needs. The address they come from can be changed.

## Decision

- The server gives out these files next to the web app, under `/fonts/`. The app asks there and never asks Google.
- All 727 files are in the Docker image, 36 MB together. A browser downloads only the few that a title needs.
- A script fetches them when the image is built, from the list in the version of Flutter that builds the app. They aren't in the repository. The script knows one SHA-256 checksum of the whole set and stops when it doesn't match.
- The names of the files have the version of the font in them, so a browser may keep them for a year.
- The fonts are under the SIL OFL 1.1, which ADR-0080 allows for fonts. The license is with the files and on the licenses screen, and the fonts are in `PROVENANCE.md`.
- A web app built without the script works as today, with boxes. The fonts matter only for the image and for the test in a browser.

## Options considered

- **Allow Google in the security policy:** no work, but Google would see the address of everyone who opens a library, and the app wouldn't work in a home network without the internet.
- **One Japanese font inside the app:** simple, but every visitor would download megabytes at the start, and Korean or Thai titles would still be boxes.
- **Only the files for Japanese, Chinese and Korean:** 27 of the 36 MB, so there is little to save, and other scripts and emoji would be missing.
- **The server fetches a file from Google when someone needs it:** a small image, but the server would connect to the internet without being asked, and it would fail without it.
- **The files in the repository:** no download while building, but every clone would grow with every new version.

## Consequences

- An update of Flutter can change the list. Then the build stops until we update the checksum.
- Building the image needs one more address, `fonts.gstatic.com`.
- Many Chinese and Japanese letters share a code but have different shapes. Flutter chooses by the language of the browser, so a title in kanji only can get the Chinese shapes. The API doesn't say in which language the main title is, so we leave it for now.
- Checked on 2026-12-28 in Chrome with our server and its policy: with the address changed, the app asked it for one file, and a Japanese title showed correctly. The trial used another font in place of Noto.
