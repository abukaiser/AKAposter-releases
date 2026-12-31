# AKAposter releases

**Create. Design. Inspire.** Poster, flyer and social graphics editor for Android 7.0 and newer.

The app looks here for new versions (Settings, Updates). The files are under [Releases](https://github.com/abukaiser/AKAposter-releases/releases).

| File | For |
|---|---|
| `AKAposter-<version>-arm64-v8a.apk` | Almost every phone from the last years. Take this one |
| `AKAposter-<version>-armeabi-v7a.apk` | Older 32-bit phones |
| `AKAposter-<version>-x86_64.apk` | Emulators, some Chromebooks |
| `latest.json` | Read by the app: version, changes, sizes and checksums |

To install the first time, copy the APK to the phone, open it and allow installation from this source. After that the app updates itself.

All releases are signed with the same key. SHA-256 of its certificate:
`1991f81b5fe2aa939193f75a0f9606b25c827da9a965d354fd224a4eb82ed754`

## The download page

`docs/` is the page that "Send the app" shares, served by GitHub Pages at https://abukaiser.github.io/AKAposter-releases/. Its button always gets the newest release.

## The 1.0.0 folder

`1.0.0/` holds the first test build. It has a temporary debug key and no update feature, so newer versions cannot install over it. To move on from it: Settings, "Back up all designs", uninstall, install the new version, restore.
