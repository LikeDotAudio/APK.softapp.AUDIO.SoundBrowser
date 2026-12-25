# Manual — Sample Browser & Recorder

This manual uses ASD-STE100 Simplified Technical English.

## Purpose
You find sounds, listen to them, trim them, record new ones and load them to a pad. The tile `Sample Browser & Recorder` opens the Sampler on this view. The code is in `AUDIO.Sampler`.

![Sound browser view of the Sampler](../%F0%9F%93%B8Shots/browser.png)

*The sound browser before you choose a folder.*

## Before you start
* Use a current Chrome or Edge browser. The folder picker needs the File System Access API. Other browsers give a file picker.
* Open the portal that serves `APK:Softapps`. A plain `file://` page does not work.

## Start
1. Open the Launch Pad.
2. Select the tile `Sample Browser & Recorder`.
3. Wait for the Sampler to show the view.

You can also open this address directly: `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/browser`.

## Screen
The left pane has the tabs FILES, Favorites, THE CLOUD and RECORDER, and a filter box. The right pane shows waveforms. The transport has Rewind, Play, Loop, Favorite and Load to pad.

## Operation
**CAUTION:** The browser asks for folder read permission. Give permission only for a sound folder.

1. Select **Choose folder…**.
2. Select a folder of audio files.
3. Select a waveform to hear the sound.
4. Use the arrow keys to move to the next sound.
5. Press `I` to set the start of a chop at the playhead.
6. Press `O` to set the end of the chop.
7. Hold Shift with `I` or `O` to set a fade.
8. Press Enter, or select **Load to pad**.
9. Select the Favorite button to keep a sound in the Favorites tab.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| The tree is empty | The folder has no audio files | Choose another folder. |
| THE CLOUD shows an error | The folder has no `sample_cloud_data.PEAK` | Run the sample analyzer on the folder. |
| Recording does not start | The browser has no AudioWorklet or no microphone permission | Give microphone permission in a current browser. |
| The tile is not on the Launch Pad | The portal serves an old image copy | Rebuild `WEB.OsApi` and `WEB.Frontend-Assets` with `up-stack.sh`, then reload. |
| The tile opens a folder, not the panel | `display.json` has no `app` value | Restore the `app` line and run `build_os_manifests.py`. |

## Limits
* Auto preview stops after five seconds.
* The recorder captures raw samples, not a compressed file.
* This repository holds no code. Changes to the panel go into `AUDIO.Sampler`.
* The view opens in your browser only. Your settings stay in that browser.
