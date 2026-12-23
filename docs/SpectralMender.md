# Spectral Mender: user guide

Spectral Mender repairs recorded audio on a track: clicks, mouth clicks, noise bursts, dropouts, hum, and anything you can select in a spectrogram (a cough, a squeak, a ringing phone). It works by **capture**: the plug-in records the track once while Live plays, you repair the capture in its window, and from then on it plays the repaired audio back in place of the original, sample-accurately. Outside the repairs the audio passes through untouched, bit for bit, at zero latency.

![Spectral Mender](img/spectralmender/spectralmender.png)

## Install / load in Ableton Live 12
- `tools/install.ps1 -Plugin "Spectral Mender"` (or the release zip's `Install.cmd`), then **Options > Preferences > Plug-Ins > Rescan**. It appears under **Plug-Ins > VST3 > HeadIntoSound > Spectral Mender**.
- Put it on the audio track to repair (mono or stereo), usually first in the chain.
- Latency 0. The Standalone app opens an audio file instead of capturing (Open, Play, Export).

## Quick start
1. Press **Arm**, then play the track in **Arrangement View** through the part to repair. The capture stops with the transport. Play it again to capture more, or to capture over a part after you edited it.
2. Press **Find & fix**. Clicks, mouth clicks, noise bursts, dropouts and hum are found and repaired in the background.
3. Listen. **Q** (or the **Repaired / Original** buttons) switches A/B; **Hear removed** plays only what the repairs take out.
4. For anything else: select it in the display and press **R**.

The capture files live in `%APPDATA%\HeadIntoSound\Spectral Mender\captures`; the Live set only stores a reference and the list of repairs.

## The display
- Spectrogram of the capture (repaired), frequency on a mel scale. **W** or **Wave** shows the waveform.
- **Wheel** zooms time, **Shift + wheel** scrolls, **Ctrl + wheel** zooms frequency. **0**, **Fit** or a double-click shows everything; **Z** zooms to the selection.
- The strip at the bottom is an overview of the whole capture: click or drag it to move the view.
- **Display** (bottom bar) sets the colour range: pull the left end up to hide the noise floor.
- **Follow** scrolls the zoomed view with the playhead; **Orig** displays the audio as captured.
- Repairs are drawn as coloured outlines (amber: automatic; violet: selection repairs; blue: hum and dropouts). Click one to select it in the list; double-click to select what it covers.
- **Right-click** opens a menu: restore or disable the repair under the mouse, repair the selection in any mode, remove the tone under the mouse from the whole take.

## Selecting (left strip)
| Tool | Key | Selects |
|---|---|---|
| **Time** | T | a time span, all frequencies |
| **Box** | B | a time span and a frequency band |
| **Lasso** | L | a shape you draw around a sound |
| **Brush** | P | what you paint over; **[ ]** or **Alt + wheel** sets the size |

With Lasso and Brush, **Shift + drag** adds a shape and **Alt + drag** subtracts one. **Esc** clears the selection.

## AUTO REPAIR
| Control | What it does |
|---|---|
| **Find & fix** (Shift+F) | Finds what is ticked in the whole capture and repairs it. Runs again from scratch each time (the previous automatic repairs are replaced). |
| **Sensitivity** | Higher finds more, and weaker, problems. 50 is the default. |
| **Clicks** | Clicks and crackle: pickup, keyboard, edits, digital ticks. |
| **Mouth clicks** | Short high clicks of a voice; repaired in the high band only. |
| **Noise bursts** | Short noisy bursts (mic pops, scratches); pulled down above ~2 kHz. |
| **Dropouts** | Digital dropouts, where the audio freezes for a few samples. |
| **Hum** | Steady hum and whine tones of the whole take. |
| **Guitar pops** | The thump of a pickup switch, a bad cable or a bumped pickup. The low thump is taken away and the notes under it stay. Turn it off for drums and percussion. |
| **Widen** | Repairs a little more around each click, when a tail is left. |
| **Clear auto** | Removes every automatic repair; selection repairs stay. |

Presets in the **⋯** menu: Speech / podcast, Guitar / instruments (guitar pops on, no mouth-click or burst detection on picking), Vinyl / heavy clicks, Gentle.

## SELECTION
| Mode | Key | Use it for |
|---|---|---|
| **Replace** | 1 | Rebuilds the selection from the audio around it: clicks, coughs, squeaks, a ringing phone. A very short full-band selection is interpolated sample by sample. |
| **Attenuate** | 2 | Pulls the selection down to the level of its surroundings: tames what sticks out, keeps the character. **Strength** sets how far. It does not reduce a steady tone (that is its own surroundings): use Gain or Remove tone. |
| **Pattern** | 3 | Copies the most similar nearby audio over the selection: works inside busy music. |
| **Gain** | 4 | Changes the level of the selection by **Gain** dB: a resonance, a harsh band. |

- **Repair** (R or Enter) applies the mode to the selection.
- **Find clicks** (F) looks for clicks only inside the selection, a little more sensitively.
- **Remove tone** (Box selection) finds the strongest tone in the band and removes it from the whole take.
- Repairs do not stack: a new repair replaces the repairs it overlaps (Gain repairs and tone removal excepted).

## REPAIRS
- The list of every repair; the filter shows All, Automatic, Manual or Disabled.
- The box at the left of a row turns the repair on or off (**E**).
- **Prev / Next** (Left / Right) step through the repairs and show each one.
- **Restore** (Del) removes the repair: the original audio comes back.
- **Listen** (Standalone) loops the audio around the repair; switch Q to compare.

## Top and bottom bar
- **Undo / Redo** (Ctrl+Z, Ctrl+Shift+Z): 100 steps, for every edit.
- **Bypass stale**: when the track changed since the capture, play it as it is instead of the old repairs.
- **Out gain**: level of the repaired parts only.
- Warnings appear under the top bar: the track changed since the capture (re-capture it), a capture file is missing, the sample rate differs.

## Re-capturing
Play over a part again with **Arm** on to capture it again. When the audio there is the same, your repairs move to the new capture automatically. When it changed (you edited the clip), the old repairs no longer play there: Undo brings them back.

## Menu (⋯)
- **Detection preset**, **Reset the display range**, **Clear all repairs**.
- **Locate missing capture files...**: point at a folder that holds the capture files (after moving a project to another computer).
- **Move the capture files to...**: moves this instance's capture files to another folder (not while recording).
- **Open the capture folder**, **Diagnostics > Host log**, **Shortcuts...**
- **Agent control**: lets an AI agent on this computer see and change the repairs of this track. On by default, saved with the project.

## Working with an agent
With `hisagent` set up (see `docs/AGENT_GUIDE.md` in the repository's root), an agent such as Claude Code can do the repairs with you: "clean up the clicks on the vocal track", "take out the cough at 0:42", "what did you remove?". It sees the spectrogram, uses the same repairs, measures the result, and can repair an audio file without Live.
- The bottom bar shows what it is doing. The repairs appear in your list, and **Undo** takes back each of its steps.
- It cannot hear. Listen with **Q** and **Hear removed** before you keep the result.

## Shortcuts (?)
![Shortcuts](img/spectralmender/spectralmender_shortcuts.png)

Keyboard shortcuts need the plug-in window to have keyboard focus: click in the display first.
