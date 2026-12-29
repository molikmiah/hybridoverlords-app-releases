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

## Stable "always latest" downloads

Every publish also updates a rolling per-app release `<app>-latest` whose assets keep the **same
filename forever** (replaced on each release), so a storefront or website can link to one URL and
never be edited again:

| App | Stable download (always current) |
|---|---|
| Samurai Chop | `https://github.com/molikmiah/hybridoverlords-app-releases/releases/download/samuraichop-latest/SamuraiChop.pkg` (or `.dmg`) |
| DAWReel | `https://github.com/molikmiah/hybridoverlords-app-releases/releases/download/dawreel-latest/DAWReel.pkg` (or `.dmg`) |
| ChordSmith | `https://github.com/molikmiah/hybridoverlords-app-releases/releases/download/chordsmith-latest/ChordSmith.pkg` (or `.dmg`) |

The rolling releases are tagged `samuraichop-latest`, `dawreel-latest`, `chordsmith-latest`; the
pinned, never-changing builds live under `<app>-v<version>`. `latest.json` carries both the pinned
URLs (`pkg` / `dmg`) and the stable ones (`latest_pkg` / `latest_dmg`).

### Gumroad

- **Link once, never touch Gumroad again:** put the stable `.pkg` URL above in the product's
  *Content → Link* (one link per product). Every release is then live for buyers the moment
  `publish-release.sh` runs.
- **Or keep the file on Gumroad (buyers-only download):** replace the product file on each release
  (existing buyers automatically get the new file), or automate it with Gumroad's file-upload API
  (OAuth token with the `edit_products` scope: `POST /v2/files/presign` → `PUT` parts → `POST
  /v2/files/complete` → attach the returned `file_url` via `PUT /v2/products/:id`).

### Automated Gumroad upload (optional)

`scripts/publish-release.sh` can also replace the paid Gumroad product's files on every release:

```sh
export GUMROAD_ACCESS_TOKEN=...     # Settings → Advanced → Application → Full access → Generate access token
export GUMROAD_PRODUCT_ID=...       # GET https://api.gumroad.com/v2/products?access_token=... (product "id")
RELEASE_NOTES="what's new" ./scripts/publish-release.sh
```

You can also point it at an env file (`GUMROAD_ENV_FILE=/path/gumroad.env`, keys `access_token` and
an optional `GUMROAD_PRODUCT_ID`), and `GUMROAD_PRODUCT_ID` accepts a comma-separated list when one app
has several listings (e.g. DAWReel Pro + Free ship the same binary).

The script then runs Gumroad's file-upload API for you: `POST /v2/files/presign` → `PUT` each
part to its presigned URL (capturing ETags) → `POST /v2/files/complete` → `PUT /v2/products/:id`
with `files[][url]` for the new uploads. `files[]` on the product update is a **full replacement**
(old files are deleted — the "delete old file, upload new one" flow), so buyers on Gumroad get the
new build straight away. Because a file embedded in the product description (`rich_content`
`fileEmbed` nodes) cannot simply be deleted, the script does the swap in two PUTs: add the new
files next to the old ones and capture their ids from `file_id_mappings`, then repoint the
`fileEmbed` nodes to the new ids and drop the old files — the description text stays untouched. `GUMROAD_FILES=pkg` limits the upload to the `.pkg` (default `pkg,dmg`).
Keep the token in the environment only — never commit it.

## Publishing

Each private repo has `scripts/publish-release.sh`:

```sh
./scripts/build.sh && ./scripts/make-installer.sh
RELEASE_NOTES="what's new in one line" ./scripts/publish-release.sh
```

It uploads `dist/*.pkg` + `dist/*.dmg` to the versioned release (`<app>-v<version>`) and to the
rolling `<app>-latest` release (fixed asset names), then updates `latest.json` for that app. GitHub Releases has no bandwidth cap on public repos; files must be
under 2 GiB each.

## Support

hello@hybridoverlords.com — https://hybridoverlords.com
