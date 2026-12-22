# Notewright: what changed

The version is shown next to the name in the plug-in, and at the start of every line of
`%APPDATA%\HeadIntoSound\Notewright\playback.log`. Newest first.

## 0.7.0 (21 Dec 2026)

Chords are found in every mode, and edits end cleanly where a take was cut off.

- **Chords are marked "not a single note" in Auto too**, and more of them in every mode. A note is a chord when a second
  note sounds steadily above the one that is followed (power chords with their root, double stops), or when neither its
  fundamental nor its octave is there. On the guitar takes every chord blob is marked now (Auto found none before).
  Single notes stay notes, including a lead note over an open string that rings on under it. No sung or bass note is
  marked in Auto.
- Open projects in Auto are analysed with the new rule: a note that is now marked keeps its edits but plays as recorded
  until it is reset (as in 0.6.0 for a mode change).
- **The end of a take that stops in the middle of a note**: an edited note now meets the recording there over 30 ms
  instead of 5 ms. The small step that `measure` reported there is gone. The same holds at the very start of a take.
- Analysis takes about twice as long (a 103 s guitar take in 2.3 s), in the background as before.
- Known limit: two lead notes that ring into each other for a moment (the old one 12 to 20 dB under the new one) are
  still followed as the louder one.

## 0.6.0 (17 Dec 2026)

Tracking modes: say what is on the track, and the notes are found better.

- **Tracking mode per track**: the button next to Arm, or `settings {"mode": "guitar"}` for agents. Auto (as before, the
  default), Vocal (C2 to C6), Guitar (E2 to E6), Bass (B0 to G4). The lowest and highest note can be changed in the same
  menu. It tunes detection only and never changes audio by itself.
- **A chord no longer shows as one low note** in a mode with a range. What is below the lowest note is marked "not a
  single note" instead of being moved up an octave.
- **What is not a single note plays as recorded, to the sample, and takes no edits**, in every mode. An edit on
  everything skips it, and agents are told how many were skipped. Level and Note off no longer work on a chord either; a
  project that has such edits keeps them until the note is reset.
- **Changing the mode analyses the capture again**: no need to play it again. It asks first when notes have edits. The
  edits stay where the same note is found, and the footer (or `settings`) says how many stayed and how many were lost.
  The undo history ends there.
- `status` shows the mode, its range, and how many notes are not single notes.
- A project with a mode other than Auto needs 0.6.0. Auto projects can still be read by 0.5.0.

## 0.5.0 (17 Dec 2026)

Fixes from the first session in Live with an agent.

- **"The track changed since the capture" no longer appears for a clip that is the same.** Live renders a warped or
  transposed clip a little differently each time, and the plug-in compared sample by sample. It now compares what is
  heard: notes, timing, level and tone. It warns after about a second of a clear difference (another clip, 50 ms off, a
  semitone, 6 dB) and stops warning when it matches again. The message says which bars, what differs, and whether the
  capture or the live track is playing there. Bypass stale uses the same test.
- **Keep the slide into the note** (right-click a note; agents: `glide: "keep"`, or `bend` in %). Changing the pitch of a
  note that is bent or slid into now can bend the slide with it: it starts where it did and ends on the new pitch,
  instead of overshooting and falling back.
- `measure` no longer reports pieces of a slide, or very short notes, as out of tune.
- `open` on a file that is open gives that track; a file worked on before goes on with its saved session; `"new": true`
  starts over.
- `status` says bar 1 is unknown until the host has played, and how the input compares with the capture.
- Projects that use no kept slide can still be read by 0.4.0.

## 0.4.0 (17 Dec 2026)

Agents can work on the notes: everything the editor does, from Claude Code (MCP) or the command line.
Guide: `docs/AGENT_GUIDE.md`.

- New program `nwagent.exe`: lists tracks and notes, edits (all operations of a call are one undo step), draws pictures
  of the notes, renders, measures where notes landed, saves versions, changes settings. It also opens a WAV without a DAW.
- The editor shows what an agent did: its notes are outlined and the footer says what changed.
- **Agent control** switch at the bottom of the note inspector, on by default, saved with the project.
- Fixed: Harmonics, Brightness, Steadiness and Morph (new in 0.3.0) were not heard in the plug-in. They were drawn and
  saved, but only the offline tool applied them. 0.3.0 was never installed.

## 0.3.0 (9 Dec 2026)

The sound editor: the tone of a note, not only its pitch and timing. All of it is in the note inspector, works on the
selected notes and is saved with the project.

- **Harmonics**: twelve bars, one per harmonic of the note (1 = the fundamental). Drag a bar up or down, -24 to +12 dB;
  double-click a bar for the recorded level.
- **Brightness**: tilts all harmonics, in dB per octave (-6 to +6). Above 0 brighter, below 0 darker.
- **Steadiness**: holds the tone of the note still. At 100 % every moment of the note has the note's average tone.
- **Morph to next**: blends the tone of the note towards the tone of the note after it (for the last note: the one
  before). The loudness of the note stays.
- A note with a changed sound shows a small "sound" tag.
- Capturing the same audio again now also carries over Attack, Sibilants and the sound settings (it carried pitch,
  formants, level, timing and note off).
- Documents saved by 0.2.x load as before.

## 0.2.1 (8 Dec 2026)

- A click on a note, a drag, a key step or a change in the inspector **no longer plays the note**. Only the host plays.
  The old behaviour is the **Play notes on click** switch at the bottom of the note inspector, off by default.
- Moving or resizing a note no longer doubles the sounds around it: the consonant before a moved note and any tick in
  the pause next to it come out once (they could come out two or three times, as a click). Pauses that are squeezed
  or barely stretched are no longer scrambled.
- Note inspector: **Attack** (soft / hard start of a note) and **Sibilants** (level of its s, t, f and breath sounds).
  Both show as a small tag under the note (A, S).
- Other tracks: each track gets its own tint (the host's track colour when it tells) and a legend with its name.
- `playback.log` now really has the count of track blocks that differed from the capture (0.2.0 left it out).
- When a capture file is missing (project moved, folder renamed), the warning has a **Locate...** button: choose the
  folder the files are in now.
- Chords are recognised: a stretch where more than one note sounds is drawn grey with "chord", and Correct pitch
  leaves it alone.
- A capture made at another sample rate passes the live audio through, and the warning says so.
- Documents saved by 0.2.0 load as before.

## 0.2.0 (8 Dec 2026)

Playback
- Inside a captured stretch the plug-in plays **its own recording** of the track, with the edited notes in it, instead
  of mixing the edited notes into what the track sends at that moment. What plays under and between the edits is now
  always the audio they were made from. 5 ms fades at both ends of a capture. Outside it the track passes through.
- **Bypass stale** now switches to the track as it is now (recording and edits off) when the track changed.
- New edits made while the song plays fade in over 10 ms instead of switching.
- `playback.log`: one line per run of the transport, with block sizes, position jumps, late callbacks, the time of our
  own block and how many blocks of the track differed from the capture.

Editing
- **Note inspector** on the right: pitch (note, cents, Hz), pitch modulation, pitch drift, formants, amplitude and
  note off for the selected notes. Drag a field; double-click it for the recorded value.
- **Other tracks**: the notes of the other tracks that have the plug-in show as grey bars behind this track's notes.
- **Double-click** a note resets only the value of the tool in use. **R** resets all edits of the note.
- **G**: pitch to the grid (was double-click with the Pitch tool).
- The pitch line follows drift and vibrato edits while dragging.
- Vibrato above 100 % no longer exaggerates the slides into and out of a note.
- Drift is split into the note's slope (removed first) and its wander.

## 0.1.0 (first install)

Capture of a track in Live, notes with pitch, drift, vibrato, formant, gain and timing tools, the Correct pitch and
Flatten drift sliders, key detection and Snap to scale, hearing notes while stopped, undo, state in the Live set.
