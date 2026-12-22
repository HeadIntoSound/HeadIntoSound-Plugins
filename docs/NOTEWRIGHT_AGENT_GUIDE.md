# Notewright for agents

An agent (Claude Code, or anything that speaks MCP or can run a program) can work on the notes of a track like a
person does in the editor: look, edit, listen back, correct, undo. Both work on the same notes. What an agent does
shows in the open editor at once (outlined notes, "Agent: ..." at the bottom) and is a normal undo step.

## Setup

`nwagent.exe` is the only piece besides the plug-in (the same version). For Claude Code:

    claude mcp add notewright -- "<folder>\nwagent.exe" mcp

Without MCP, the same commands from a shell: `nwagent tracks`, `nwagent notes from=10 to=20`,
`nwagent edit '{"ops":[...]}'`, `nwagent edit @ops.json`. `nwagent help` lists everything.

Nothing goes over the network: the plug-in listens on a named pipe of this computer, open to the same Windows user
only. **Agent control** at the bottom of the note inspector switches it off for a track (saved with the project).

## Two ways to work

- **On a track in the DAW.** Put Notewright on the track and capture the part. `tracks` finds it. The DAW plays;
  Notewright has no transport of its own.
- **On a WAV, without a DAW.** `open` analyses the file in the background (no window, no sound, no audio device). Edits
  are saved as they are made to `%APPDATA%\HeadIntoSound\Notewright\agent\<name>.notewright`. `open` the same WAV again and
  you get the track that is open, or its saved session goes on (`opened` in the reply says which); `"new": true` starts
  over next to it. A WAV that was written again since starts fresh, and its older sessions are listed.
  `render` writes the result. The WAV is never changed. `close` when done (forgotten ones close after 12 hours).
  These sessions do not move into a DAW project.

## The loop

1. `tracks`, `status`: what is there, the tracking mode, the key, the tuning, warnings. If the mode is `auto` and you know
   what is on the track, set it first: `settings {"mode": "guitar"}` (or `vocal`, `bass`).
2. `notes` and `look`: the list has the numbers, the picture the shape of the phrase. 5 to 15 s per picture.
3. `versions {"save": "before"}`.
4. `edit`: all operations of a call are one undo step. If one fails, nothing changes.
5. `measure`: renders the edited notes as they play and analyses them again. Work through `check`.
6. Repeat 4 and 5. Then say what changed and let the user listen; `settings {"hearOriginal": true}` switches to the
   recording for comparing.

| Want | Edit |
|---|---|
| A note a bit flat | `{"notes":"1:17","snap":true}` or `{"notes":"1:17","note":"A3"}` |
| A phrase nearer to the key, still human | `{"notes":{"from":12,"to":20},"correct":{"centre":70,"drift":30,"to":"scale"}}` |
| Less vibrato on a held note | `{"notes":"1:7","vibrato":60}` |
| A late note 40 ms earlier | `{"notes":"1:9","move":-40}` |
| Half the way to the grid | `{"notes":{"from":12,"to":20},"quantise":{"grid":"1/8","strength":50}}` |
| A string bend that goes too far | `{"notes":"1:25","note":"C5","glide":"keep"}` or `{"notes":"1:25","bend":55}` (55 % of the way) |
| Two notes heard as one | `{"notes":"1:20","split":19.5}` |
| A bit more than now | `{"notes":"selected","add":{"gain":1.5,"brightness":1}}` |

## Good to know

- **Find out the key first.** If `status` shows a `tuning_note`, the part was sung between the semitones: the detected
  key and "nearest semitone" are guesses, and snapping sends some notes the wrong way. Ask, or look at the other tracks.
- Notes are named with C4 = MIDI 60, as in the editor. Live calls the same note C3.
- `"all"` is every note that is heard. Notes under a newer take are left out (`{"take": 1}` reaches them).
- Note ids stay while notes are edited. Split, join and a new capture change them: ask for the notes again.
- Touching notes share an edge, so moving one resizes its neighbour. `edit` warns when there was no room.
- `"note": "not a single note"` is a chord, or a pitch outside the mode's range. It plays as recorded and takes no edits of
  any kind. An edit on `"all"` or a time range skips it and says so (`skipped`); naming only such notes is an error.
- **Tracking mode**: `settings {"mode": "guitar", "lowest": "D2"}`. It tunes detection only. Changing it finds all notes of
  the capture again (the reply comes when that is done, with the counts) and gives them new ids. When notes have edits it
  is refused until you add `"confirm": true`: ask the user first. Edits stay where the same note is found; `edits` in the
  reply says how many were `kept` and `lost`. The undo history ends there. A version saved before the change brings back the notes it was saved with.
- `quantise` and bar positions need the tempo. In a DAW it is known once the transport has run with the plug-in on the
  track. For an opened file: `settings {"bpm": 92, "bar1": 0.0}`.
- **Put the plug-in first in the chain**, before amps and effects. It then hears the clean note, and turning a knob on
  an amp does not make the capture out of date.
- `status` has `input_vs_capture`: whether the track still sends what was captured. "Rendered slightly differently" is
  fine (a warped or transposed clip is never the same twice). "Different audio" comes with `differs`: where, and how.
- `glide: "keep"` is for a note that is slid or bent into. Without it the whole note shifts, so the pitch can climb past
  the target in the note before and fall back. The slide out of the note is kept by setting `glide` on the next note.
- `measure` marks pieces of a slide as `gliding` and notes under 60 ms as `short`: they have no pitch of their own and
  are only listed under `check` when they are far off.
- Undo is shared with the user. Look at `undo_steps` before undoing more than your own last edit. While the user is
  dragging a note, an edit waits, then gives up without changing anything.
- `measure` judges pitch, level and clicks. It does not know whether it sounds good, and very short or quiet scraps
  read less exactly. A "possible click" can be a breath or the end of a take that was cut off.
- Edits of 1 to 3 semitones stay natural. Larger ones usually want `formants` checked by ear.
- Recording: `settings {"arm": true}`, the DAW plays the part once from the Arrangement, `settings {"arm": false}`,
  `status {"wait": 60}`.

## For developers

`src/agent/`: `Pipe` (named pipe), `Hub` (requests to the message thread; long work off it), `Commands` (what can be
done), `Audio.h` (render and measure from snapshots), `Tools.h` (the texts agents read), `nwagent.cpp` (MCP, command
line, sessions without a DAW). One request and one reply per connection, each a line of JSON: `{"cmd": "notes",
"args": {}}` to `\\.\pipe\Notewright-<process id>`. Tests: `nwagent --selftest`.
