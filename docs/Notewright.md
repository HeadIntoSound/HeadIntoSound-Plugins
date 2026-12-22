# Notewright: user guide (0.6 draft)

Notewright edits the pitch and timing of a recorded **single voice**: a vocal, a bass line, a lead guitar played one note at a time. It works by **capture**: the plug-in records the track once while Live plays, shows the take as notes, and from then on plays **its own recording** of that stretch of the track, with your edited notes in it, sample-accurately and at zero latency. Outside the captured stretch the track passes through untouched. What changed in each version: [CHANGELOG](../CHANGELOG.md); the version is shown next to the name in the plug-in.

Chords and several voices at once cannot be edited: they are marked "not a note" and play as recorded. Choose the **tracking mode** that fits the track (below) so that they are recognised.

![Notewright](img/notewright/notewright.png)

## Install / load in Ableton Live 12
- Unzip the release, close Live and double-click `Install.cmd`, then **Options > Preferences > Plug-Ins > Rescan**. It appears under **Plug-Ins > VST3 > HeadIntoSound > Notewright**.
- Put it on the audio track to edit (mono or stereo), first in the chain, before compressors and reverbs.
- Latency 0.

## Quick start
1. Choose what is on the track with the button next to **Arm** (Vocal, Guitar, Bass, or leave it on Auto).
2. Press **Arm**, then play the track in **Arrangement View** through the part to edit. The capture stops with the transport. Play another part to capture it as well.
3. The take appears as notes after a moment ("Analysing..."). Each blob is one note: its height on the grid is the pitch you sang, its thickness the level. The line through it is the exact pitch.
4. Drag a note up or down to change its pitch, or pull **Correct pitch** to the right to move every note towards the grid.
5. Play the track to hear the edit in the song. Clicks and drags make no sound. **Hear original** switches back to the take as recorded.

The capture files live in `%APPDATA%\HeadIntoSound\Notewright\captures`; the Live set stores a reference and your edits.

## Tracking mode
The button next to Arm says what is on the track. It tunes how notes are found, nothing else: it never changes the sound by itself.

| Mode | Notes | Tuned for |
|---|---|---|
| **Auto** | any | the general setting, the default |
| **Vocal** | C2 to C6 | slides, wide vibrato; breaths and consonants are not notes |
| **Guitar** | E2 to E6 | pick attacks, bends, hammer-ons, string noise between notes |
| **Bass** | B0 to G4 | low notes, slides, fret noise |

- **Lowest note** and **Highest note** in the same menu change the range: for drop tunings, a 7-string, a very low or high voice.
- **Grey blocks marked "not a note"** are chords, or a pitch outside the range. They play exactly as recorded and take no edits; Correct pitch and every other edit skips them. They are drawn next to the neighbouring notes, not at a pitch of their own.
- You can change the mode at any time: the capture is analysed again, you don't have to play it again. If notes have edits it asks first. The edits stay where the same note is found; the footer says how many stayed and how many were lost. Undo does not go back past the change.

## The display
- Rows are semitones (the keyboard on the left names them), time runs left to right. The notes of the key are always marked: their rows are lighter, they carry a green bar on the keyboard, and the tonic has the longest bar and a tinted row. The key box shows the detected key ("Key: auto (A major)").
- **Orange blobs**: notes. **Yellow**: selected. The bright line is the pitch after your edits; the faint line is what was sung. A thin ghost line marks where an edited note came from.
- **Wheel** scrolls pitch, **Shift + wheel** scrolls time, **Ctrl + wheel** zooms time, **Ctrl + Shift + wheel** zooms pitch. **F** fits everything. Drag the ruler to move the view.
- The ruler shows Live's bars; the vertical lines are bars, beats and, zoomed in, eighths and sixteenths. They appear once Live has played (the plug-in learns the tempo from the transport). Before that the ruler shows seconds.
- The footer shows the note under the mouse: its sung pitch, its edit and its length.

## Hearing notes
- Live plays. A click on a note, a drag or a change in the inspector makes **no sound**: play the track to hear the edit in the song.
- If you want a note to play when you click or change it while Live is stopped, turn on **Play notes on click** at the bottom of the note inspector (off by default, remembered per instance). A thin green line shows where it plays; **Esc** or a click on the background stops it.

## Selecting
- Click a note. **Shift + click** adds or removes one. Drag on the background for a rubber band. **Ctrl + A** selects all, **Esc** none.
- Edits apply to every selected note.
- **Double-click** a note: the value of the tool in use goes back to the recording (Pitch tool: the pitch; Drift: drift 100 %; Vibrato: 100 %; Formant: 0; Gain: 0 dB). The other edits stay. **R** resets all of them at once (timing stays).
- **Right-click** a note for a menu: pitch to the grid, start on the nearest sixteenth, reset, mute, split here, join with the next note.

## The note inspector
The panel on the right shows the selected note (with several selected: the first one) and changes all selected notes. Drag a field up or down, or sideways; **double-click a field** to set it back to the recording.

| Field | What it is |
|---|---|
| **Pitch** | The note it will sound at and the cents above or below it; under it the frequency in Hz. With several notes selected they all move by the same amount. |
| **Pitch modulation** | How much vibrato is kept (the Vibrato tool). 100 % = as sung. |
| **Pitch drift** | How much of the slow wandering inside the note is kept (the Drift tool). |
| **Formants** | The voice's colour in cents (the Formant tool; 100 ct = 1 semitone). |
| **Amplitude** | The note's level in dB (the Gain tool). |
| **Attack** | How the note starts. Below 0 it fades in (up to 140 ms at -100 %) and its consonant is turned down: soft. Above 0 its consonant and first 50 ms are lifted, up to 6 dB: hard. It changes the level only; the recorded attack is not made shorter. |
| **Sibilants** | The level of the note's unvoiced sounds (s, t, f, breath: the consonant up to 200 ms before the note and anything unvoiced inside it), in dB. The sung part keeps its level. -24 dB takes a harsh "s" almost out. |
| **Brightness** | Tilts the harmonics of the note, in dB per octave: above 0 brighter, below 0 darker. The fundamental keeps its level, so a brighter note is also a little louder. |
| **Steadiness** | Holds the tone still inside the note. At 100 % every moment of the note has the note's average tone; the pitch and the loudness still move as sung. |
| **Morph to next** | Blends the tone of the note towards the tone of the next note (for the last note: the one before). The loudness stays. |
| **Harmonics** | Twelve bars, one per harmonic (1 is the fundamental, 2 an octave above it, 3 a fifth above that...). Drag a bar: -24 to +12 dB. Double-click a bar for the recorded level. |
| **Note off** | Silences the note (Delete). |

Below: what was sung, the length, the vibrato that was found and the take. The panel hides when the window is narrower than 860 px.

### The sound of a note
Brightness, Steadiness, Morph and the Harmonics bars change the tone of the sung part of a note: the levels of its harmonics. They leave the pitch, the timing and the unvoiced sounds (s, t, breath: use **Sibilants**) alone, and a note with all of them at zero is the recording, untouched. A note with a changed sound shows a "sound" tag.

- To make a dull note cut through: Brightness +1 to +3, or lift bars 3 to 6.
- To take a nasal or boxy colour out: pull down the one or two bars that stick out.
- To even out a note whose vowel wobbles: Steadiness.
- To make a note sound like the vowel of the next one: Morph to next.

The bars follow the note: harmonic 2 of a higher note is at a higher frequency. Harmonics above the twelfth move only with Brightness. Very high notes have fewer harmonics than twelve; the bars above the last one do nothing.

## Other tracks
With the plug-in on several tracks, each editor shows the notes of the other tracks as **grey bars** behind its own notes, at their place in the song, so you can tune a harmony against the lead. They follow edits made in the other editors. They cannot be edited from here: open that track's plug-in. **Other tracks** in the toolbar hides them. Each track has its own tint, and the legend at the top of the roll says which is which. Live does not tell a plug-in the name or colour of its track, so there the legend says "Track 1", "Track 2"; hosts that do tell show the real names and colours.

## Tools
| Tool | Key | Drag on a note |
|---|---|---|
| **Pitch** | 1 | Up/down: pitch, in semitone steps (**Alt**: free). Sideways: move the note in time. An edge: make it longer or shorter. The note's start (or the dragged edge) sticks to a grid line when it comes close (**Alt**: free). |
| **Drift** | 2 | Up/down: how much of the slow pitch drift inside the note is kept (0 % = held flat). |
| **Vibrato** | 3 | Up/down: how much vibrato is kept (0 % = none, above 100 % = more). |
| **Formant** | 4 | Up/down: the voice's colour, in semitones, without changing the pitch (down = bigger, darker). |
| **Gain** | 5 | Up/down: the note's level in dB. |
| **Split** | 6 | Click inside a note to cut it in two. |

Pitch moves keep the voice's colour (formants stay where they were) unless you change them with the Formant tool.

## Correcting a whole take
- **Correct pitch** (0-100 %): moves each note's centre towards the nearest grid note. 100 % puts every note exactly on it. It works on the selection, or on all notes when nothing is selected.
- **Flatten drift** (0-100 %): removes the slow wandering inside each note. Vibrato is kept. Even at 100 % a little natural movement stays, so held notes don't sound like a synth; for a natural lead, 30-50 % is usually enough.
- **Snap to scale**: the grid is the notes of the key instead of every semitone. **Key** is detected from the take; pick it yourself when the detection is wrong (short takes are often ambiguous).
- The grid is standard tuning, A = 440 Hz.

**Bends and slides.** When a note is bent or slid into, changing its pitch shifts all of it, and the pitch can climb past the new note and fall back. Right-click the note and choose **Keep the slide into the note**: the slide then starts where it did and ends on the new pitch. For the slide down after it, choose the same on the next note.

A good start for a vocal: Correct pitch 70-100 %, Flatten drift 30-60 %, then fix by hand what still sounds off. Notes that were split wrongly: join them with **J** before correcting. If a held note sounds robotic, lower its Drift edit back towards 100 % (the Drift tool on that note) rather than lowering Correct pitch.

## Keys
| Key | Does |
|---|---|
| Ctrl + Z / Ctrl + Y | Undo / redo |
| Up / Down | Selected notes a semitone up / down (**Alt**: 10 cents) |
| Delete | Mute / unmute the selected notes |
| R | Reset the selected notes to the recording (pitch, drift, vibrato, formant, gain, mute; timing stays) |
| G | Pitch of the selected notes to the nearest grid note |
| J | Join the selected note with the next one |
| Q | Selected notes start on the nearest sixteenth of Live's grid (length kept) |
| S | Split the note under the mouse there |
| 1-6 | Tools |
| F | Fit the view |

## Top bar
- **Arm**: record while the transport plays. **Hear original**: the take as recorded. **Bypass stale**: where the track is clearly different from the capture, play the track as it is now instead of the recording and its edits (without it the plug-in keeps playing its recording, and a red message asks you to capture again). The slider on the right is the output level.
- Amber messages tell you when a capture file is missing or its sample rate differs from the set's. If a file is missing because the captures folder moved, press **Locate...** on the message and choose the folder it is in now.

## Changing the track after a capture
The plug-in plays its recording of the captured stretch, not what the track plays now. If you replace the clip, move it, transpose it or clearly change a device before Notewright, a red message says in which bars the track is different and what you hear there: **Arm** and play that stretch again. Small differences (Live renders a warped clip a little differently each time) are not reported. Put Notewright first in the track's chain, before amps and effects: turning their knobs then never makes the capture out of date. Play it from Arrangement View at the same place: a clip launched in Session View does not sit at the same place in the song.

## Agents
An AI agent can work on the same notes, through `nwagent.exe` (see [AGENT_GUIDE.md](AGENT_GUIDE.md)). Its edits appear in
the open editor: the notes it changed are outlined for a moment and the footer says what it did. Ctrl+Z undoes them like
your own. **Agent control** at the bottom of the note inspector switches this off for the track.

## Limits in 0.6
- One voice at a time. Chords are left as recorded. Two lead notes that ring into each other are followed as the louder one.
- The tempo grid assumes one tempo for the whole song: with tempo changes the bar lines are only right near the playhead.
- Very deep vocal fry at the end of a phrase can show as its own low note. Leave it or mute it.
- Large pitch moves (more than about 5 semitones) and long stretches (more than 1.5x) start to sound processed.
