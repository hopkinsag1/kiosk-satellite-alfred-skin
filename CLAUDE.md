# Alfred (Bat Cave) voice skin

A plugin for Kiosk Satellite that replaces the voice overlay on the wall tablets with a glowing bat. This repo is public (Apache-2.0), so nothing private goes in it: no home IPs, entity names, tokens or household details. `README.md` is written for end users.

## Layout

- `src/io/github/hopkinsag1/alfred/`: the plugin. `AlfredPlugin` is the entry class, `SkinController` drives the states, `BatArt` and `BatPath` draw the bat, `Trace` draws the voice lines.
- `tests/`: headless tests (`AlfredSkinTest`, `TraceTest`).
- `sdk/` and `tools/`: copied from jxlarrea/kiosk-satellite-plugins. Do not edit them by hand; update them from upstream and note it in `CHANGELOG.md`.
- `kiosk-satellite-plugin.json`: the manifest (id, version, capabilities, settings).
- `assets/`, `docs/`: icon, thumbnail and README pictures.

## Build and test

Needs Python 3, JDK 17 or newer, and an Android SDK with `platforms;android-35` and `build-tools;35.0.0`.

```bash
python3 tools/test.py
python3 tools/build.py --android-platform 35
```

The build writes `dist/alfred-bat-voice-skin-<version>.zip`. Run the tests before saying a change works. The tests are headless, so a change to how the skin looks still needs a check on a real tablet.

## Releases

- Every push builds a ZIP in GitHub Actions (Build workflow).
- A release is a GitHub release tagged with the version, such as `v0.3.3`. The Release workflow attaches the files Kiosk Satellite installs from.
- Bump `version` in `kiosk-satellite-plugin.json` and add a `CHANGELOG.md` entry in the same change.
- Publishing a release is outward-facing. Ask Adam first.
- Kiosk Satellite refuses a ZIP over a copy installed from this repository. Test builds go on a kiosk that does not have the plugin installed from the repo.
