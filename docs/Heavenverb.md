# Heavenverb: user guide

Heavenverb is a stereo VST3 reverb pedal with 12 reverb "machines", modelled on a **modern multi-machine reverb pedal** (2013): Room, Hall, Plate, Spring, Swell, Bloom, Cloud, Chorale, Shimmer, Magneto, Nonlinear and Reflections. The original's algorithms are proprietary, so Heavenverb recreates the documented behaviour and character of each machine, not its code. Put it after an amp plug-in (Chime 30, Crystal 120, Ferv 65).

![editor](img/heavenverb/heavenverb.png)

## Install / load in Ableton Live 12
- `tools/install.ps1 -Plugin "Heavenverb"` (or the release zip's `Install.cmd`), then **Options > Preferences > Plug-Ins > Rescan**. It appears under **Plug-Ins > VST3 > HeadIntoSound > Heavenverb**.
- Stereo in and out; a mono track works too (the input feeds both sides). **Input** chooses Stereo, Mono L or Mono Sum.
- Zero latency. There's no limiter (it's a pedal); the output is clamped at +6 dBFS as a safety net.
- The editor scales from 75 % to 150 %: drag its corner.

## The panel
| Control | What it does |
|---|---|
| **Machine selector** | Picks the machine. Click a name or turn the knob. Knob positions stay put when you switch, as on the pedal. With **Spillover** on, the old machine's tail rings out under the new one. |
| **Decay** | Reverb time, shown in seconds (RT60 at 1 kHz). The very top of the knob is the "+" step, up to 3× the machine's maximum. On **Magneto** and **Nonlinear** this knob is **Time**, on **Reflections** it is **Size** (sq ft). |
| **Pre-Delay** | 0 to 1.5 s before the reverb (375 ms at noon). On **Magneto** and **Nonlinear** this knob is their **Feedback** instead (each keeps its own value, so your pre-delay is still there when you come back). |
| **Mix** | 0 = dry only, **8 = dry and wet at equal level**, 10 = wet only. Every machine is calibrated so Mix means the same on all of them. |
| **Tone** | High-frequency damping of the tail and the wet top end. **Damping** on Reflections. |
| **Param 1 / Param 2** | Two machine controls on big knobs (the label shows which). **Right-click** one to assign any control of the current machine; the choice is saved per machine with the set. |
| **Mod** | Modulation depth, a different flavour per machine (chorusing, tape wow, tap wander…). **PD Mod** on Reflections. |
| **ON** footswitch | Effect on/off (red LED). With **Persist** on, the tail keeps ringing after you switch off. |
| **HOLD** footswitch | Click to latch, or keep the mouse down longer than 0.4 s for a momentary hold (blue LED). **Infinite** sustains the tail and keeps adding what you play; **Freeze** locks the tail as it is and mutes the input. Pick the mode in the advanced strip. |
| **TAP** footswitch | Tap 2–4 times to set Pre-Delay (or Time on Magneto / Nonlinear) from your tempo; it turns PD Sync off. The green LED blinks at the current time. |

The **display** shows the machine and Decay, the control you just moved with its value, or the preset name after a preset change. If it ever shows **RESET**, the engine caught an invalid number and cleared itself (it shouldn't happen).

### Machine strip (left box)
Every control of the current machine. All machines have **Low End**: more or less low frequencies in the tail.

| Machine | Character | Decay | Its controls |
|---|---|---|---|
| **Room** | Small live rooms | 0.2–20 s | Size (Studio, Club), Diffusion (softens the early reflections) |
| **Hall** | Concert halls | 0.5–20 s | Mid (mid-range decay), Size (Concert; Arena = huge and slow to build) |
| **Plate** | Studio plate: fast, dense, no room cues | 0.5–20 s | Size (Small = splashy, Large = lush) |
| **Spring** | Amp spring tank, with the drip and twang | 0.8–10 s | Dwell (Clean, Combo, Tube, Overdrive: how hard the tank is driven), Springs (1–3) |
| **Swell** | Reverb that fades in after each note, like a volume pedal | 0.5–20 s | Rise (0.08–4 s), Mode (Wet = only the reverb swells; Dry = the whole signal swells in) |
| **Bloom** | A tail that blooms and grows after the note | 0.5–20 s | Length (bloom time), Feedback (more bloom; high values build up on purpose) |
| **Cloud** | Huge, smeared ambience | 1–50 s | Diffusion (grainy at 0, smooth at 10) |
| **Chorale** | A choir of up to 8 singers (bass, tenor, alto, soprano) sings the reverb tail; it swells in rather than plucking | 0.5–20 s | Vowel (AAHHOO, AAHH, AAHHOH, OH, OOOHOH, OOOO, Random), Resonance (Mild, Medium, High: how sharp the vowel is and how little plain reverb is left). Mod adds singers (2 at 0, 8 at 10) and loosens their tuning and vibrato; Tone adds breath |
| **Shimmer** | Pitch-shifted reverb | 0.5–20 s | Shift 1 and Shift 2 (−1 oct … +2 oct in semitone steps, plus +Oct&5th and ±10 cent detunes; Shift 2 can be Off), Amount, Mode (Input = shift once; Regen = cascading shifts in the loop; In+Reg = both) |
| **Magneto** | Multi-head tape echo smeared into a reverb | Time 0.2–1.5 s | Heads (1, 2, 3, 4, 6), Spacing (Even, Uneven), Ping Pong, Diffusion. Feedback (on the second knob) above about 9.8 runs away like a real tape echo; a guard keeps it from blowing up. |
| **Nonlinear** | Gated and reverse reverbs | Time 50 ms–2 s | Shape (Swoosh, Reverse, Ramp, Gate, Gauss, Bounce), Diffusion, Late Decay and Late Level (a normal reverb behind the effect), Mod Speed, Chop (tremolo). Feedback (on the second knob) repeats the shape. |
| **Reflections** | The early reflections of a small room around the amp | Size 100–1000 sq ft | X (the amp's left–right position; it pans the dry signal too), Y (front–back), Shape (Square, Rectangle, Oblong) |

Changing any of these while playing is click-free (the presets are tested against each other).

### Advanced strip (right box; ADVANCED in the top bar hides it)
| Control | What it does |
|---|---|
| **Hold Mode** | Infinite or Freeze (see HOLD). Saved per preset. |
| **Persist** | On: the tail rings out when you switch the effect off. Off: it fades out with the effect. |
| **Boost/Cut** | ±3 dB of output level, per preset. |
| **PD Sync** | Locks Pre-Delay (or Time on Magneto / Nonlinear) to the Live tempo: 1/32 … 1/2, with dotted and triplet values. Off uses the knob. |
| **PD Feedback** | Repeats the pre-delay into the reverb: slap echoes before the tail. Not on Magneto / Nonlinear. |
| **Mod Rate** | Speeds up or slows down every machine's modulation (×0.25 to ×4); Mod stays the depth. |
| **Width** | Stereo width of the reverb, 0 % (mono) to 150 %. The dry signal isn't touched. |

### Top bar (globals, not stored in presets)
- **Kill Dry:** removes the dry signal, so Mix becomes the reverb level. Use it on a return track at 100 % wet.
- **Spillover** (on by default): machine and preset changes let the old tail ring out.
- **Input:** Stereo, Mono L, Mono Sum. **Output:** −18 to +12 dB.

## Presets
Default, Studio Room, Live Club, Concert Hall, Arena Wash, Bright Plate, Splashy Small Plate, Surf Spring, Combo Spring, Volume Swell Pad, Auto Swell, Bloom Garden, Resonant Bloom, Cloud Nine, Grainy Cloud, Choir Loft, Monk Chant, Heaven Shimmer, Fifth Cascade, Detune Doubler, Tape Echo Verb, Tape Echo Swirl, Reverse Gate, Gated Drums, Small Booth, Amp In The Corner, Infinite Pad (press HOLD).

These are starting points. A preset sets everything except the top-bar globals and the Hold/Effect switches.

## Notes
- **Checked by `hvtool --selftest`** at 44.1, 48 and 96 kHz: Decay against the measured RT60 (within 10 %), stereo spread, Magneto echo times (±1 ms), Nonlinear shapes, Swell ramps, Shimmer pitch, Freeze/Infinite stability, and stability at extreme settings. `hvtool --presets` loads every preset from every other one and checks for clicks.
- Cloud, Bloom, Chorale and Shimmer ring past the displayed Decay by design: their diffusion, bloom or pitch regeneration adds to the tail.
- No hardware or impulse responses were available to compare against. The timbres, the modulation amounts and the wet-level calibration are set from the manuals and by ear, so expect to tweak presets after a listening session.
- CPU: up to about 3 % of one core at 48 kHz (`hvtool --bench`: Reflections 630 ns/sample and Nonlinear 560 are the heaviest); briefly double while a Spillover tail rings out under a new machine.

## AI assistants (agent control)
Heavenverb can be read and adjusted by an AI assistant (for example Claude Code) through the free HeadIntoSound AI tools (`hisagent`, the "headintosound" MCP server). An assistant can see the plug-ins open in your DAW, read the parameters, the input and output levels and the preset, change parameters, load presets, and play an audio file through a hidden copy of the plug-in to try settings (nothing is played aloud and your recording is never changed). Parameters it sets are outside the plug-in's undo; it tells you what it changed and the values before.

The small **AI** badge in the top-right corner of the window shows what an assistant did a moment ago. Click it to switch **Agent control** off for this instance (the badge is crossed out); the switch is saved with your project. Nothing leaves your computer: the plug-in only answers programs of your own Windows user.
