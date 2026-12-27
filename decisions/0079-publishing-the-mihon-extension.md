# ADR-0079: Publishing the Mihon extension

- Status: Proposed
- Date: 2026-12-27

## Context

ADR-0078 leaves the way to publish the extension, and the key that signs it, for a separate decision. Mihon installs and updates extensions from stores that a person adds with a link. An extension that isn't in any of them has to be installed by hand, gets no updates and is marked as obsolete.

A store is an [index file](https://github.com/mihonapp/tachiyomix/tree/main/index), as JSON or Protobuf. It names the key that signs the extensions and holds a list of them, or the address of such a list.

## Decision

**Our own store**

- A person adds one link in Mihon: `https://getbayun.com/mihon/index.json`. This address never changes.
- That file is in the `website` repository. It has the name of the store, the key and the address of the list. It changes only when one of them does.
- The list, `extensions.json`, belongs to a release of the `mihon` repository on GitHub, next to the APK and the icon. The index points to the list of the latest release, so publishing doesn't touch the website.
- Both files are JSON. There is no index in the older format, because the extension needs Mihon 0.20.1 anyway.

**Releases**

- A tag such as `v0.1.0` starts a workflow that runs all checks, builds and signs the APK, writes the list from the same build and prepares a draft of a release. The project owner publishes it.
- The workflow stops when the version of the tag and the extension differ, or when the version code doesn't grow.
- A release that is out is never changed. A mistake is fixed by the next one.

**The key**

- The project owner creates one key, only for this extension. Nobody else gets it, and it never gets into a repository, a log or a chat.
- The workflow reads it from the secrets of a GitHub environment that only version tags can use and that waits for the approval of the owner each time.
- The owner keeps a copy with its password outside GitHub.

## Options considered

- The index and APK files in the `website` repository: everything in one place, but every release needs a second PR, and the history keeps every APK forever.
- An address on GitHub instead of our domain: no website involved, but moving the files later would mean that everyone adds the store again.
- GitHub Pages in the `mihon` repository: publishing in one place, but it needs a domain of its own for one file.
- Signing on the owner's computer: the key never leaves it, but every release needs this computer and steps done by hand.
- An existing shared store: people already have it, but ADR-0078 rejects it.

## Consequences

- The key can't be replaced quietly. When it is lost, or gets into the wrong hands, everyone has to remove the extension, install it again and connect again.
- GitHub sees the address of a person who checks for updates or downloads the extension. GitHub also hosts the website, so this isn't a new party.
- Test builds have a different key, so they have to be removed before installing the first release.
- To check on a device before the first release: adding the store, installing from it, an update, and that Mihon follows the redirect that GitHub uses for files of the latest release.
