# Development ideas — AUDIO.SoundBrowser

These ideas are visible in the files and the history. This page is not a plan. Roadmap items are only in the root `roadmap.htm`.

## Raw capture for samples
The recorder uses AudioWorklet float blocks and not MediaRecorder (`AUDIO.Sampler/libControl/SoundBrowser/SoundRecorder.jsx:22`). The comment says a lossy stream is wrong for a sample that will be pitched.

## The pointer can reverse
Add an `index.html` here and point `app` at it. Then the tile opens this repository. Nothing in the Launch Pad code needs a change.

## Why the code did not move here
The Sampler compiles all its panels into one bundle and tests that bundle. A separate repository for one panel needs a versioned module boundary. Nothing needs that boundary yet.
