# The plug-ins for agents

An agent (Claude Code, or anything that speaks MCP or can run a program) can work on a plug-in that is open in the DAW
the way a person does: see its state, change it, check the result by measuring, undo. It uses the same controls and the
same undo history as the plug-in's window.

| Plug-in | What agents can do |
|---|---|
| Spectral Mender (from 1.1.0) | Everything: spectrogram, search, repairs by hand, measure, render, undo, parameters |
| Notewright | Everything, through its own server (`nwagent`, see the Notewright agent guide) |
| Quell (resonance suppressor) | Status with what it cut (deepest and average cut, the frequencies it cut most, a hint), parameters, presets, a look at the editor, offline processing |
| intocomp (compressor) | Status with gain reduction on the loud parts, average and maximum, the controls of the current model and a hint, parameters, presets, a look at the editor, offline processing |
| Sibil (de-esser) | Status with what it caught (sibilants, reduction, where the Ss sit, a hint for the next move), parameters, presets, a look at the editor, offline processing |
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

## intocomp (compressor)
intocomp evens out loud and quiet moments. You cannot hear it: `status` tells you what it did since the last `status`.

1. Level first: the user plays the loudest part, then `status` -> `gain_reduction.peak_after_input_trim_dbfs`. Set `input` so it is near -10.
2. `presets {"plugin": "intocomp", "load": "Vocal Gentle Leveling"}`; `preset_use` says what each is for. Presets never change `input`.
3. The vocal plays again. `status` -> `gain_reduction.on_loud_parts_db` is the number to judge by: 2 to 7 dB is usual, 7 to 12 is strong (rap, dense mixes). `average_db` is lower because it counts the quiet moments too.
4. One move at a time, only with the controls `model.controls` lists. More compression: `opto_reduction` or `hyb_reduction` up, `fet_input` up (and `fet_output` down by about as much), `tube_threshold` down.
5. Match the level with `output` before the user compares: louder always seems better.

Try settings offline first: `process {"product": "intocomp", "preset": "Vocal Smooth Lead", "file": "C:/vocal.wav", "set": {"input": 6}}`. The reply has the same numbers under `plugin_report`, and loudness before and after.
In `process` and `params`, lists take the option's name or its number from 0: `"fet_ratio": "8:1"` or `1`.

## Sibil (de-esser)
Sibil turns down the sharp "s", "sh", "t" and "ch" sounds of a vocal. You cannot hear them: `status` tells you what it did since the last `status`.

1. `presets {"plugin": "sibil", "load": "Male Vocal"}` (or Female Vocal, Rap / Spoken, Default...).
2. The user plays the vocal. `status` -> `deessing`: `sibilants_caught`, `per_minute`, `reducing_percent_of_the_time`, `max_reduction_db`, `average_reduction_db_while_reducing`, `loudest_s_reading_db`, `sibilance_centre_hz` and a `hint`.
3. Follow the hint, one small move at a time: `params {"plugin": "sibil", "set": {"threshold": -14}}` (lower catches more), `range` for depth, `freq`/`top` to move the S range to `sibilance_centre_hz`.
4. Read `status` again after the vocal played, then tell the user what you changed and ask them to listen for a lisp (too much) or sharp Ss (too little).

Usual results: 2 to 8 dB off the Ss, working under 15 % of the time. Reducing far more often means it is catching cymbals, breath or bright vowels.
Try settings offline first: `process {"product": "Sibil", "preset": "Female Vocal", "file": "C:/vocal.wav", "set": {"threshold": -14}}`.

## Quell (resonance suppressor)
Quell turns down harsh, ringing frequencies (nasal honk, boxy mids, piercing 2-5 kHz, whistling air) only at the moments they stick out of the sound around them, then lets them back. It goes after the de-esser in a vocal chain.

1. `presets {"plugin": "quell", "load": "Vocal Smooth"}` (or Vocal Harshness, Vocal Boxy Mids, Vocal Air Tamer, Gentle Polish...).
2. The user plays the vocal. `status` -> `suppression`: `deepest_cut_db`, `average_cut_db_all_frequencies`, `cutting_over_3db_percent_of_the_time`, `most_reduced` (frequency and average cut) and a `hint`.
3. One small move at a time: `depth` for how much (5 is moderate, 10 firm), `selectivity` for how far a peak must stick out before it is cut (higher = only the worst), `low`/`high` to keep it to one region, `sharpness` for narrow (high) or broad (low) cuts.
4. Read `status` again, tell the user what you changed, and suggest they compare with `listen` = Delta (only what is removed: it should sound like thin, harsh rings, not like the voice).

Usual results: 0.3 to 1.5 dB on average over all frequencies, deepest cuts 4 to 12 dB. Much more makes a voice dull. A strong cut that sits at one frequency all the time is a fixed resonance: a static EQ cut may sound better there.
Try settings offline first: `process {"product": "Quell", "preset": "Vocal Smooth", "file": "C:/vocal.wav", "set": {"depth": 4}}`.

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
