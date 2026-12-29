# Hybrid Overlords — App Releases

Public download builds for Hybrid Overlords macOS audio apps, plus the update manifest that
powers the **CHECK FOR UPDATES** button inside each app.

| App | Download (latest) | Plugin formats |
|---|---|---|
| **ChordSmith** | [Releases → chordsmith](https://github.com/molikmiah/hybridoverlords-app-releases/releases?q=chordsmith) | VST3 + AU (MIDI effect / instrument) |
| **Samurai Chop** | [Releases → samuraichop](https://github.com/molikmiah/hybridoverlords-app-releases/releases?q=samuraichop) | VST3 + AU (instrument) |
| **DAWReel** | [Releases → dawreel](https://github.com/molikmiah/hybridoverlords-app-releases/releases?q=dawreel) | VST3 + AU (instrument / video recorder) |

Each app has its own releases, tagged `<app>-v<version>`:

- **`.pkg`** — double-click installer (installs the VST3 + AU into `/Library/Audio/Plug-Ins`)
- **`.dmg`** — drag the bundles onto the **Audio Plug-Ins** link inside

Builds are unsigned while the Apple Developer ID is pending — right-click the installed bundle →
**Open** the first time (or `xattr -dr com.apple.quarantine "<bundle>"`).

## `latest.json` — in-app version checker

The apps (ChordSmith, Samurai Chop, DAWReel) fetch this file on editor open (and when you press
**CHECK FOR UPDATES**) and compare their built-in version:

```
https://raw.githubusercontent.com/molikmiah/hybridoverlords-app-releases/main/latest.json
```

```json
{
  "schema": 1,
  "updated": "2026-12-29T12:00:00Z",
  "apps": {
    "samuraichop": {
      "name": "Samurai Chop",
      "version": "0.21.0",
      "released": "2026-12-29T12:00:00Z",
      "url": "https://github.com/molikmiah/hybridoverlords-app-releases/releases/tag/samuraichop-v0.21.0",
      "dmg": "https://github.com/molikmiah/hybridoverlords-app-releases/releases/download/samuraichop-v0.21.0/SamuraiChop-0.21.0.dmg",
      "pkg": "https://github.com/molikmiah/hybridoverlords-app-releases/releases/download/samuraichop-v0.21.0/SamuraiChop-0.21.0.pkg",
      "notes": "one-line summary"
    },
    "chordsmith": { "…": "…" },
    "dawreel":    { "…": "…" }
  }
}
```

When `version` is newer than the running app, the app shows **UPDATE AVAILABLE** (and a badge on
the licence/version button) with a **GET vX** button that opens the release page in the browser.

## Publishing

Each private repo has `scripts/publish-release.sh`:

```sh
./scripts/build.sh && ./scripts/make-installer.sh
RELEASE_NOTES="what's new in one line" ./scripts/publish-release.sh
```

It uploads `dist/*.pkg` + `dist/*.dmg` to a new release here (`<app>-v<version>`), then updates
`latest.json` for that app. GitHub Releases has no bandwidth cap on public repos; files must be
under 2 GiB each.

## Support

hello@hybridoverlords.com — https://hybridoverlords.com
