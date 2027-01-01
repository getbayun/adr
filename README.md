# Architecture decision records

Every design decision behind [Bayun](https://github.com/getbayun/bayun), a self-hosted library server for comics, ebooks and audiobooks.

## Rules

1. One decision is one file: `decisions/NNNN-short-title.md`. Numbers are never reused.
2. A new ADR starts from [TEMPLATE.md](TEMPLATE.md) with the status **Proposed**. The project owner accepts it.
3. The content of an accepted decision doesn't change. A change is a new ADR, and the old one gets the status **Superseded by ADR-NNNN**.
4. A PR in a code repository gives the number of the ADR it follows.
5. Rejected ideas stay too, with the status **Rejected**.

Statuses: Open, Proposed, Accepted, Rejected, Superseded.

## Index

| No. | Decision | Status |
|---|---|---|
| [0001](decisions/0001-adrs-in-a-separate-repo.md) | ADRs in a separate repository | Accepted |
| [0002](decisions/0002-clean-room.md) | Clean room | Accepted |
| [0003](decisions/0003-rust-axum-server.md) | Server in Rust with Axum | Accepted |
| [0004](decisions/0004-flutter-mobile-app.md) | Mobile app in Flutter | Accepted |
| [0005](decisions/0005-flutter-web.md) | Web app in Flutter Web | Accepted |
| [0006](decisions/0006-sqlite-sqlx.md) | SQLite with SQLx | Accepted |
| [0007](decisions/0007-data-model.md) | Data model | Accepted |
| [0008](decisions/0008-file-identity.md) | File identity | Accepted |
| [0009](decisions/0009-progress-position.md) | Progress position | Accepted |
| [0010](decisions/0010-shared-progress.md) | Shared progress for ebooks and audiobooks | Proposed |
| [0011](decisions/0011-rest-openapi.md) | REST and OpenAPI | Accepted |
| [0012](decisions/0012-device-tokens.md) | Device tokens | Accepted |
| [0013](decisions/0013-cbz-only-mvp.md) | CBZ-only MVP | Accepted |
| [0014](decisions/0014-mihon-first-client.md) | Mihon as the first client | Accepted |
| [0015](decisions/0015-modular-monolith.md) | Modular monolith | Accepted |
| [0016](decisions/0016-dependency-licenses.md) | Dependency licenses | Accepted |
| [0017](decisions/0017-pages-and-thumbnails.md) | Pages and thumbnails | Accepted |
| [0018](decisions/0018-project-license.md) | Project license | Accepted |
| [0019](decisions/0019-no-rust-in-the-app.md) | No Rust in the app at first | Proposed |
| [0020](decisions/0020-epub-and-pdf-in-scope.md) | EPUB and PDF in scope | Accepted |
| [0021](decisions/0021-kind-and-format.md) | Content kind separate from format | Accepted |
| [0022](decisions/0022-pdf-support.md) | PDF support | Proposed |
| [0023](decisions/0023-epub-on-the-server.md) | EPUB support on the server | Proposed |
| [0024](decisions/0024-epub-engine.md) | EPUB engine in the app | Open |
| [0025](decisions/0025-editions-and-trackers-in-scope.md) | Editions and trackers in scope | Accepted |
| [0026](decisions/0026-edition-model.md) | Model of editions and publication lines | Accepted |
| [0027](decisions/0027-tracker-architecture.md) | Tracker architecture | Proposed |
| [0028](decisions/0028-mangabaka-first-tracker.md) | MangaBaka as the first tracker | Proposed |
| [0029](decisions/0029-tracker-secrets.md) | Storing tracker tokens | Proposed |
| [0030](decisions/0030-visual-language.md) | Visual language of the app | Accepted |
| [0031](decisions/0031-navigation.md) | Navigation and layout on different screens | Accepted |
| [0032](decisions/0032-accounts-and-profiles.md) | Accounts and profiles | Accepted |
| [0033](decisions/0033-roles-and-access.md) | Roles and library access | Accepted |
| [0034](decisions/0034-clean-room-scope.md) | The clean room covers every similar project | Accepted |
| [0035](decisions/0035-material-3-expressive.md) | Theme based on Material 3 Expressive | Accepted |
| [0036](decisions/0036-accept-ideas-list.md) | Accepting the list of ideas | Accepted |
| [0037](decisions/0037-podcasts-and-magazines.md) | Podcasts and magazines in the model, support later | Accepted |
| [0038](decisions/0038-podcast-and-magazine-model.md) | Podcast and magazine model | Accepted |
| [0039](decisions/0039-collections-lists-relations.md) | Collections, reading lists and relations | Proposed |
| [0040](decisions/0040-saved-filters.md) | Saved filters | Open |
| [0041](decisions/0041-reading-history.md) | Reading history | Accepted |
| [0042](decisions/0042-detecting-file-changes.md) | Detecting file changes | Accepted |
| [0043](decisions/0043-backups.md) | Backups | Accepted |
| [0044](decisions/0044-reader-settings.md) | Reader settings | Accepted |
| [0045](decisions/0045-online-metadata.md) | Online metadata | Proposed |
| [0046](decisions/0046-review-queue.md) | Review queue for new files | Proposed |
| [0047](decisions/0047-annotations.md) | Bookmarks, highlights and notes | Proposed |
| [0048](decisions/0048-text-audio-sync.md) | Text synchronized with a recording | Proposed |
| [0049](decisions/0049-mobi-azw3-fb2.md) | MOBI, AZW3 and FB2 | Open |
| [0050](decisions/0050-age-limits.md) | Age limits | Proposed |
| [0051](decisions/0051-oidc-sign-in.md) | OIDC sign-in | Proposed |
| [0052](decisions/0052-import-from-other-servers.md) | Import from other servers | Proposed |
| [0053](decisions/0053-full-text-search.md) | Full-text search in books | Proposed |
| [0054](decisions/0054-english-base-language.md) | English as the base language, many interface languages | Accepted |
| [0055](decisions/0055-name-bayun.md) | The product is called Bayun | Accepted |
| [0056](decisions/0056-logo.md) | Logo and icon | Accepted |
| [0057](decisions/0057-non-commercial-project.md) | A non-commercial, self-hosted-only project | Accepted |
| [0058](decisions/0058-domain-and-identifiers.md) | Domain, organization and identifiers | Accepted |
| [0059](decisions/0059-universe.md) | A universe connects series of different kinds | Accepted |
| [0060](decisions/0060-repository-layout.md) | Repository layout | Accepted |
| [0061](decisions/0061-public-content-in-english.md) | Everything public is in English | Accepted |
| [0062](decisions/0062-code-quality.md) | Clear, readable and testable code | Accepted |
| [0063](decisions/0063-accessibility.md) | Accessibility is a requirement | Accepted |
| [0064](decisions/0064-strict-tables-and-time.md) | Strict tables and time in milliseconds | Accepted |
| [0065](decisions/0065-cataloguing-cbz.md) | How a CBZ file gets into the catalogue | Accepted |
| [0066](decisions/0066-notify-licenses.md) | CC0-1.0 and BSL-1.0 for folder watching | Accepted |
| [0067](decisions/0067-volumes-and-chapters.md) | Volumes and chapters in one series | Accepted |
| [0068](decisions/0068-unusual-names.md) | Brackets, volumes and ranges in names | Accepted |
| [0069](decisions/0069-cbz-fingerprint.md) | A CBZ is recognised by its list of contents | Accepted |
| [0070](decisions/0070-pages-and-permanent-ids.md) | A table of pages and permanent IDs | Accepted |
| [0071](decisions/0071-api-rules.md) | Rules of the API | Accepted |
| [0072](decisions/0072-running-the-server.md) | Running the server | Accepted |
| [0073](decisions/0073-scan-queue-and-quiet-hours.md) | Scan queue, quiet hours and the list of jobs | Accepted |
| [0074](decisions/0074-creating-thumbnails.md) | Creating thumbnails | Accepted |
| [0075](decisions/0075-pages-without-jpeg-xl.md) | Pages for devices without JPEG XL | Accepted |
| [0076](decisions/0076-titles-and-search.md) | More titles of a series, and search | Accepted |
| [0077](decisions/0077-progress-and-readings.md) | How progress becomes a reading | Accepted |
| [0078](decisions/0078-mihon-extension.md) | How the Mihon extension works | Accepted |
| [0079](decisions/0079-publishing-the-mihon-extension.md) | Publishing the Mihon extension | Accepted |
| [0080](decisions/0080-app-packages.md) | What the app is built from | Accepted |
| [0081](decisions/0081-app-code-layout.md) | Layout of the app's code | Accepted |
| [0082](decisions/0082-own-expressive-components.md) | Our own Material 3 Expressive components | Accepted |
| [0083](decisions/0083-sign-in-in-a-browser.md) | Signing in in a browser | Accepted |
| [0084](decisions/0084-web-app-from-the-server.md) | The web app comes from the server | Accepted |
| [0085](decisions/0085-connecting-with-a-link-or-qr.md) | Connecting with a link or a QR code | Accepted |
| [0086](decisions/0086-progress-in-lists.md) | Progress in lists, and what to read next | Accepted |
| [0087](decisions/0087-fonts-for-other-scripts.md) | Fonts for other scripts in a browser | Accepted |
| [0088](decisions/0088-app-releases-and-updates.md) | Releases and updates of the app | Accepted |
| [0089](decisions/0089-moving-through-long-lists.md) | Moving through long lists | Accepted |
| [0090](decisions/0090-comic-reader.md) | The comic reader | Accepted |
| [0091](decisions/0091-new-version-of-the-web-app.md) | A new version of the web app | Accepted |
| [0092](decisions/0092-full-screen-in-a-browser.md) | Full screen in a browser | Accepted |
| [0093](decisions/0093-thumbnails-of-pages.md) | Thumbnails of pages | Accepted |
| [0094](decisions/0094-bayun-dev.md) | Bayun Dev, a second app with early versions | Accepted |
| [0095](decisions/0095-formats-of-pages.md) | The client says which image formats it can show | Accepted |
| [0096](decisions/0096-thumbnails-of-large-jpeg.md) | Thumbnails of large JPEG pages | Accepted |
| [0097](decisions/0097-downloads-in-the-app.md) | Downloads in the app | Accepted |
| [0098](decisions/0098-progress-without-a-network.md) | The app's database and progress without a network | Accepted |
| [0099](decisions/0099-thumbnails-after-the-pages.md) | Thumbnails come after the pages of a download | Accepted |
| [0100](decisions/0100-start-of-early-versions.md) | What starts an early version | Accepted |
| [0101](decisions/0101-downloads-with-purr.md) | Downloads that a person starts go through purr | Accepted |
| [0102](decisions/0102-covers-on-the-device.md) | The app keeps covers on the device | Accepted |
