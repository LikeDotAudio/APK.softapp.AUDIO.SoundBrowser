# AUDIO.SoundBrowser

> 🔍 **Sample Browser & Recorder** — a placeholder page in the APK.audio Softapps suite. It declares itself to
> the Launch Pad and draws an empty frame; the sample browser and recorder is real, and it lives in
> [`AUDIO.Sampler`](../AUDIO.Sampler/), not here.

---

## 🧩 Architectural Role
* **Family**: AUDIO — `PODS/POD.THIN/Softapps/AUDIO/`
* **Category**: Launch Pad group `Pipeline`, sub-group `01 · Event` (`display.json`), `kind: "web"`, `class: "execution"`
* **Pipeline Stage**: EVENT (the `01 · Event` sub-group)

---

## ⚙️ Repository Overview
An independent Git repository, registered as a submodule of APK.audio at
`PODS/POD.THIN/Softapps/AUDIO/AUDIO.SoundBrowser`. It holds three things:

* `display.json` — the manifest the APK:OS Launch Pad reads (`id: "SoundBrowser"`).
* `index.html` — a header ("Sample Browser & Recorder") over an empty `#app-viewport`. It loads **no script**.
* `Documentation/` — this repository's notes.

### 📦 Where the code is
The working code is in `AUDIO.Sampler/libControl/SoundBrowser/`:

  * `SoundBrowser.jsx` — two panes: a folder tree and a grid of rendered waveform thumbnails; click to audition, Load to pad. Folder tree via the File System Access API (Chromium), a flat multi-file picker elsewhere.
  * `oaTrim.js` — the waveform trimmer.
  * `SoundRecorder.jsx` — the recorder (16 files in that folder in all).

The Sampler's `build.mjs` compiles them into `dist/app.js` (all 16 files). Edit them there and run that
repository's `./build.sh`; nothing in this repository builds or loads them.

The 16 files that used to sit in `src/` were copies of the Sampler's components; PLAN-3324.01 removed them (commit `4eeaec2`, 2026-09-26) because a copy nothing loads drifts, and a grep then reads it as live.

The display.json description ("cloud sample library explorer, waveform trimmer (oaTrim), audio recorder & sample tag search") describes the Sampler's SoundBrowser folder.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: `APK:Softapps/AUDIO/AUDIO.SoundBrowser/index.html` — served by the portal at
  `/APK:Softapps/AUDIO/AUDIO.SoundBrowser/index.html`. It draws the header and nothing else.
* **Bus**: `display.json` declares `topic: "APK.audio/Gui/Display/SoundBrowser"`. The Sampler's browser keeps favourites on `APK.audio/Gui/SoundFavorites` (`libControl/SoundBrowser/useSoundBrowseState.js` there). This repository publishes nothing.
* **Build / run / test**: none. It is static HTML; open `index.html` in a browser.
* **Remote Repository**: https://github.com/LikeDotAudio/APK.softapp.AUDIO.SoundBrowser.git (branch `main`)

---

## 🏛 Philosophy
What this repository does, and where it shows:

* **It declares itself and nothing else.** A folder with a `display.json` is an application the
  Launch Pad lists (Soft Apps law 1); this one's `index.html` has no `<script>`, so the entry is a
  name, an icon and a frame. — `display.json`, `index.html`
* **One home for the engine; a copy is a fork.** The DSP and the panel are kept once, in the
  Sampler, and reached from there by the Sampler's own page and by APK:OS's sound pages (which load
  `AUDIO.Sampler/dist/*.js`). This repository carries no second copy. — `../AUDIO.Sampler/libControl/SoundBrowser/`,
  `../AUDIO.Sampler/build.mjs` (the `dist/fx.js` comment: "a copy is a fork")
* **Where it does not hold:** the page links `../../APK:FrontEnd/styles/apkos.css`, which resolves
  to `/APK:Softapps/APK:FrontEnd/styles/apkos.css` on the portal, and no `apkos.css` exists anywhere
  in the tree — the page draws with its inline `<style>` only. — `index.html`

---

## 📚 Documentation
See [`Documentation/README.md`](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 2/2 since 2026-10-30 12:50 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
