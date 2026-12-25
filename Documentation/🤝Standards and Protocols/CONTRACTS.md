# Contracts — AUDIO.SoundBrowser

This repository keeps one file contract and one address contract. It has no bus topic, port, route handler, environment variable or command.

## Manifest: `display.json`
The Launch Pad walker reads this file. It is the only registration of the tile.

| Key | Value here | Kept by |
|---|---|---|
| `name` | `Sample Browser & Recorder` | `display.json:2` |
| `icon` | `🔍` | `display.json:3` |
| `group` | `Pipeline` | `display.json:4` |
| `subGroup` | `01 · Event` | `display.json:5` |
| `description` | `text of the tile` | `display.json:6` |
| `app` | `…AUDIO.Sampler/index.html#/browser` | `display.json:7` |

The walker is `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`. The manifest name is fixed at `WEB.OsApi/SRC/osapi/apps.py:80`.
The function that accepts a portal `app` address is `WEB.OsApi/SRC/osapi/apps.py:113`.
The function that builds the tile is `WEB.OsApi/SRC/osapi/apps.py:118`; it copies `app` at `:156`.

## Address: a Sampler deep link
* Address: `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/browser`.
* The view name `browser` is declared at `AUDIO.Sampler/libControl/App/oaDeepLink.js:31`.
* `AUDIO.Sampler/exports.json` lists the view under `bundles.app.deepLinks` (`AUDIO.Sampler/exports.json:36`).
* `AUDIO.Sampler/test/deeplink.test.mjs` holds the list. A renamed view is a broken tile.
* The Sampler reads the hash with `AUDIO.Sampler/libControl/App/oaDeepLink.js:47`. An unknown hash changes nothing.

## What the panel stores
Favorites are in `localStorage` and on the topic `APK.audio/Gui/SoundFavorites`. The last chosen folder handle is in the IndexedDB database `oaSound`.

Recordings are kept in the IndexedDB database `oaRecordings` (`AUDIO.Sampler/libControl/SoundBrowser/oaRecordings.js:29`).

The Sampler owns the panel contracts. Read them in [the Sampler contracts](https://github.com/LikeDotAudio/APK.softapp.AUDIO.Sampler/tree/main/Documentation).

## Audit coverage
Read: `README.md`, `display.json`. This repository holds no other first-party file outside `Documentation/`.
