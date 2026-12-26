# Butler — Releases

Public download host for the **Butler** Android app, a notes app that was called Notes until 2.15. The
app's source code is in [note-taking-app](https://github.com/AzizjonKasimov/note-taking-app); this repo
holds only the built APKs and a small version manifest the in-app updater reads.

- **`version.json`** — metadata for the latest version (version code/name, APK URL, size and SHA-256, release notes). The app fetches this on launch to decide whether to offer an update, and installs the download only when its size and SHA-256 match.
- **APK downloads** — see the [Releases](../../releases) page.

To install manually, download the latest `Butler-x.y.apk` from Releases and open it on your phone
(allow installs from this source). After that, the app offers each new version when you open it, and you
tap Update.
