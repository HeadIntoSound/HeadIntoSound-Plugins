# The plug-ins for agents

An agent (Claude Code, or anything that speaks MCP or can run a program) can work on a plug-in that is open in the DAW
the way a person does: see its state, change it, check the result by measuring, undo. It uses the same controls and the
same undo history as the plug-in's window.

| Plug-in | What agents can do |
|---|---|
| Spectral Mender (from 1.1.0) | Everything: spectrogram, search, repairs by hand, measure, render, undo, parameters |
| Notewright | Everything, through its own server (`nwagent`, see the Notewright agent guide) |
| Chime 30, Crystal 120, Ferv 65, Lowdown (amps); Monkeystorm, Chorus One, Eras Delay, Heavenverb (pedals); Ultralimit (from the versions released 2026-12-22) | Status with input and output levels, parameters, presets, a look at the editor, and offline processing of audio files |

## Setup

`hisagent.exe` is the only piece besides the plug-ins. For Claude Code:

    claude mcp add --scope user headintosound -- "<folder>\hisagent.exe" mcp

Without MCP, the same commands from a shell: `hisagent plugins`, `hisagent look from=10 to=14`,
`hisagent repair '{"ops":[...]}'`, `hisagent repair @ops.json`. `hisagent help` lists everything.

Nothing goes over the network: each plug-in listens on a named pipe of this computer, open to the same Windows user
only. Each plug-in can be closed to agents on its track, and the choice is saved with the project: **Agent control** in
Spectral Mender's and Notewright's menus, the **AI** badge in the others' windows.

## Spectral Mender

Two ways to work:

- **On a track in the DAW.** Put it on the track and capture the part. `plugins` finds it. The DAW plays; the plug-in
  has no transport of its own.
- **On an audio file, without a DAW.** `open` loads it in the background (no window, no sound, no audio device). Edits are
  saved as they are made to `%APPDATA%\HeadIntoSound\Agent\sessions`. `open` the same file again and its session goes
  on; `"new": true` starts over. `render` writes the result. The file itself is never changed. `close` when done
  (forgotten ones close after 12 hours). These sessions do not move into a DAW project.

The loop:

1. `plugins`, `status`: what is there, warnings, what the user selected.
2. `look` and `measure`: the picture, and what a search would find. Zoom to 1 to 10 s for detail.
3. `find`, `repair`: every call is one undo step. If one part of a call fails, nothing changes.
4. `measure` again: work through `check`. `look {"show": "both"}` shows before and after.
5. Say what changed and let the user listen. `params {"set": {"hearOriginal": true}}` switches to the recording,
   `hearRemoved` plays only what was taken away.

| Want | Call |
|---|---|
| Clean up a vocal | `find {"preset": "speech"}` |
| Only the hum | `find {"detect": ["hum"]}` |
| More clicks in one place | `find {"from": 12, "to": 14, "sensitivity": 75, "detect": ["clicks", "mouth"]}` |
| A cough, a ringing phone | `repair {"ops": [{"from": 12.31, "to": 12.9, "low": 300, "high": 5000}]}` |
| A squeak that only sticks out | `repair {"ops": [{"from": 3.1, "to": 3.2, "low": 2000, "high": 6000, "mode": "attenuate", "strength": 80}]}` |
| A knock (over 2 ms) whose thump stays after `find` | `repair {"ops": [{"from": 0.709, "to": 0.713}]}` (tight, all frequencies) |
| A steady whistle | `repair {"ops": [{"tone": 3100}]}` |
| Take one back | `repair {"ops": [{"remove": "3fa29c01"}]}` |

## Amps, pedals and the limiter

They have no commands of their own beyond these; the work is in choosing values and checking the result.

1. `plugins`, `status`: the preset, input and output levels since the last `status` (peak and RMS in dBFS, time over
   0 dBFS), latency. Levels need the DAW to play; with no audio, status says so. Ultralimit adds loudness (short-term,
   integrated, range, true peak) and gain reduction.
2. `params`: every control with its range and unit; `params {"set": {"gain": 6.5}}` sets them (values as the window
   shows them, or 0..1 with `"normalized": true`).
3. `presets`: the factory presets; `presets {"load": "Crunch"}` (by name or number) loads one.
4. `look {"editor": true}`: a picture of the window, when the user has it open.
5. `process {"file": "C:/take.wav"}`: runs an audio file through the plug-in, offline and without an audio device, with
   the settings of the open instance (`plugin`), or of a `product` with a `preset` and `set` values. It writes a 32-bit
   WAV next to the file (or to `output`) and reports peak, RMS and loudness before and after. The file itself is never
   changed.

Change a little at a time and let the user listen. Parameter changes go through the DAW's automation like a hand on
the knob would; a plug-in's own undo does not cover them.

## Good to know

- **A note can look like hum.** A note that is held or comes back all the time is a steady tone too. `find` warns with
  `hum_warning` when a tone is no multiple of 50 or 60 Hz: compare with what is played, and take it back if it is music.
- `measure` judges with the same detectors as the search. Picking, consonants and breaths can look like clicks to it, so
  `look` before repairing one more. It does not know whether something sounds good.
- "A click at a repair, not found there before" often means that the start or end of the noise reaches past the
  selection. Make the box a little longer and taller.
- A new repair replaces the repairs it touches; the reply lists them.
- Undo is shared with the user. Compare `undo_steps` before undoing more than your own last call.
- Unknown arguments are errors, so a misspelt one never passes unnoticed.
- Recording: `capture {"arm": true}`, the DAW plays the part once from the Arrangement, `capture {"arm": false}`,
  `status {"wait": 60}`.

The tools also work from a shell: `hisagent plugins`, `hisagent presets plugin=<id> load=2`,
`hisagent process product="Ferv 65" preset=0 file=C:/di.wav`.
