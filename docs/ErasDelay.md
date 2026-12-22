# Eras Delay: user guide

Eras Delay is a stereo VST3 delay pedal with 12 delay "machines" and a 30-second looper, modelled on a **modern multi-machine delay pedal** (2011). The machines are Digital, Dual, Pattern, Reverse, Ice, Duck, Swell, Trem, Filter, Lo-Fi, Tape and Bucket. The original's algorithms are proprietary, so Eras Delay recreates the documented behaviour and character of each machine, not its code. Put it after an amp plug-in (Chime 30, Crystal 120, Ferv 65), and before Heavenverb if you use both.

![editor](img/erasdelay/erasdelay.png)

## Install / load in Ableton Live 12
- Install with `tools/install.ps1 -Plugin "Eras Delay"` (or the release zip's `Install.cmd`).
- Then go to **Options > Preferences > Plug-Ins > Rescan**.
- It appears under **Plug-Ins > VST3 > HeadIntoSound > Eras Delay**.
- Stereo in and out; a mono track works too (the input feeds both sides). **Input** (GLOBALS) chooses Stereo, Mono L or Mono Sum.
- Zero latency.
- There's no limiter (it's a pedal). A transparent safety clip at 0 dBFS catches runaway repeats and Filter-machine resonance; it does nothing below −3 dBFS.
- The editor scales from 75 % to 150 %: drag its corner.
- **The looper's audio is not saved with the Live set.** Everything else (knobs, machine, the open page, MS/BPM) is.

## The panel
| Control | What it does |
|---|---|
| **Machine selector** | Picks the machine. Click a name or turn the knob. Switching is click-free. With **Spillover** (GLOBALS) on, the old machine's repeats ring out under the new one. |
| **Display** | The machine and the delay time it is actually running at. Flags: **MAX/MIN** when TIME is outside the machine's range (it runs at the limit), **÷2/×2** when a synced time was halved or doubled to fit. It also shows the control you just moved with its value, and the preset name after a preset change. **RESET** means the engine caught an invalid number and cleared itself (it shouldn't happen). |
| **MS / BPM** (top bar) | Shows the time in ms or as a tempo (60000 / ms). |
| **VALUE** | Fine time: drag, mouse wheel or arrow keys. Steps are 0.1 ms below 100 ms and 1 ms above; hold **Shift** for ×10. Greyed out while Sync is on. |
| **TIME** | 2–2500 ms (400 ms at mid-travel). Each machine has its own range (see the table); the knob keeps its value when you switch, and the display shows what the machine uses. Turning it while repeats ring bends their pitch, like the hardware (**Time Change** in GLOBALS: Glide, or Fade for a crossfade without pitch bend). |
| **REPEATS** | Feedback. **8 (3 o'clock) = unity**: the repeats sustain. Past 8 they build up and self-oscillate on every machine, as on the hardware, and settle at the loop's limiter or the machine's saturation. |
| **MIX** | 0 = dry only, **8 = dry and wet at equal level**, 10 = wet only. Every machine is calibrated so Mix means the same on all of them (unity wet at 1 kHz). |
| **FILTER** | Digital family: a tone morph. 0 = flat hi-fi; 5 (12:00) = the "analog" curve, dark and band-limited; 10 = the "tape" curve, thinner with a presence lift. It is inside the loop, so each repeat gets darker. On **Filter** it is the sweep centre (150 Hz–6 kHz). Tape: **Tape Age**. Bucket: **BBD Filter** (see below). |
| **GRIT** | Digital family: saturation inside the loop, level dependent (loud repeats compress, quiet ones stay clean); above 6 it adds 12-bit-style grain. Tape: **Bias**. Bucket: **Loss**. |
| **SPEED / DEPTH** | Digital family: modulation of the delay line (0.1–12 Hz, up to 30 cents). Tape: **Crinkle** / **Wow & Flutter**. Bucket: **Clock Rate** / **Clock Depth**. |
| **ON** footswitch | Effect on/off (red LED). With **Persist** on, the repeats keep ringing after you switch off. |
| **HOLD** footswitch | Infinite repeats while you hold the mouse down (blue LED). **Double-click** to latch it; click again to release. Hold **freezes** the loop: what is in it repeats forever, unchanged, and new playing is not added. |
| **TAP** footswitch | Tap 2–4 times to set TIME from your tempo × the **Division** (also the **T** key when the editor has focus). The LED blinks the quarter note: green when Division is a quarter, amber otherwise. Tap is off while **Sync** is on. **Hold TAP for 1 s** to switch the footswitches to the looper. |
| **Preset menu** (top bar) | The 24 factory presets. |

### The drawer: PARAMS
The current machine's own controls, then the ones every machine has:
- **Division**: Quarter, Dotted 8th, 8th, Triplet (eighth-note triplet), 16th. It scales Tap and Sync.
- **Sync**: locks TIME to Live's tempo × Division. If that is longer than the machine allows it halves until it fits (shown as ÷2).
- **Boost**: ±3 dB of output, per preset.
- **Persist**: the repeats ring out when you switch the effect off.

Steppers (`< value >`): click the arrows or use the mouse wheel; click the value to pick from a list.

| Machine | Character | Time | Its controls |
|---|---|---|---|
| **Digital** | Clean, voiced digital delay: hi-fi, analog or tape-like with Filter and Grit | 60–2500 ms | **Smear** (diffuses the repeats, 0–18), **High Pass** (thins the repeats, Off or 20–900 Hz), **Repeat Dynamics** (quiet tails die faster so your next phrase stands out) |
| **Dual** | Two delays, the second a ratio of the first | 60–2500 ms | **Time 2** (1/8 … 8/1 of TIME), **Repeats 2** and **Mix 2** with **TRACK** (follow the main knobs) or their own level, **Config** (Series: the second delay echoes the first; Parallel: delay 1 left, delay 2 right), High Pass. Tip: Parallel, Mix 0, Mix 2 up = dry left, wet right |
| **Pattern** | 16 multi-tap rhythms in stereo | 60–2500 ms per step | **Pattern** 1–16 (ping-pong, gallops, triplets, a bouncing ball, …; 16 = early reflections, a small room at about 200 ms with Smear), Smear, High Pass |
| **Reverse** | Backwards repeats: play forwards, it comes back reversed, ending on your attack | 60–2500 ms (the reversed phrase length) | Smear, High Pass |
| **Ice** | Slices of the repeats played back pitched; the slices recirculate and stack up | 60–2500 ms | **Interval** (−1 oct … +2 oct, plus ±25/50 cent detunes), **Slice** (Short, Medium, Long), **Blend** (plain delay ↔ pitched), Smear, High Pass |
| **Duck** | The repeats duck while you play and come back when you stop | 60–2500 ms | **Sensitivity** (0–17), **Release** (0.01–1 s), **Feedback** (Normal; Gate = only the last note repeats), High Pass |
| **Swell** | The repeats swell in on each note, like a volume pedal on the delay | 60–2500 ms | **Rise Time** (0.10–4 s; tip: about TIME), Smear, High Pass |
| **Trem** | Tremolo on the repeats, locked to the delay time | 60–2500 ms | **LFO** (Triangle, Square, Sine, Ramp, Saw), **Speed** (1/32 … 32/1 cycles per repeat), **Depth** (0–18), High Pass |
| **Filter** | A resonant filter sweeping the repeats, restarted by your playing | 60–2500 ms | **LFO** (±Tri, ±Sqr, ±Sine, Ramp, Saw, Random, Down, Up), **Speed**, **Depth**, **Q** (0.5–10: louder at high Q), **Location** (Pre = into the delay, Post = on the repeats), High Pass. FILTER sets the centre |
| **Lo-Fi** | Crushed, aliased, crackly repeats; at 2–20 ms with SPEED/DEPTH it is a lo-fi chorus or flanger | 2–2500 ms | **Sample Rate** (750 Hz–96 kHz), **Bit Depth** (4–32), **Lo-Fi Mix** (clean ↔ crushed), **Vinyl** (1–9 follows the repeats, 10–18 always on), **Shape** (Portable Amp, Phonograph, Clock Radio, Bullhorn, Plastic Megaphone, Old Telephone, Cell Phone, Intercom) |
| **Tape** | A single sliding-head tape echo | Normal 60–2500 ms, Fast 30–1250 ms | **Tape Speed** (Fast = brighter, tighter wow), **Low End** (0 = full lows; up = thinner, and it compounds with each repeat). On the knobs: **Tape Age** (fresh → worn and dark), **Bias** (2 = optimal; below = cleaner with extra highs; above = quieter and saturates earlier), **Crinkle** (dropouts, creases and a splice that come round every 4 s of tape), **Wow & Flutter** |
| **Bucket** | An analog bucket-brigade echo: dark, and it really is clocked, so long times alias and time changes bend the pitch | Single 40–400 ms, Double 80–800 ms | **Range** (Double = twice the stages, cleaner at the same time). On the knobs: **BBD Filter** (5 = neutral; up = darker on each repeat; down = brighter), **Loss** (darker and distorted up to 8, noisy beyond), **Clock Rate** / **Clock Depth** (chorus-like modulation) |

### The drawer: GLOBALS (not stored in presets)
- **Kill Dry**: removes the dry signal, so Mix becomes the delay level. Use it on a return track at 100 % wet. The dry stays muted while bypassed.
- **Spillover**: machine and preset changes let the old repeats ring out. Off: they fade out quickly.
- **Time Change**: **Glide** (the pitch bends as on the hardware) or **Fade** (the old and new times crossfade).
- **Input**: Stereo, Mono L, Mono Sum.
- **Looper**: **Post** records the plug-in's output and plays on top; **Pre** plays the loop into the delay.
- **Loop Level**: 8 = 0 dB, 10 = +3 dB.
- **Output**: −18 to +12 dB.

## The looper
Turn it on with the **LOOPER** button or by holding **TAP** for 1 s; the footswitches become **REC/DUB**, **PLAY** and **STOP**, and the strip under the display shows the loop.
- **REC/DUB**: record; press again to close the loop and overdub; again to just play. From Stopped it records a new loop.
- **PLAY**: closes a recording, or restarts the loop from the top.
- **STOP**: stops; PLAY restarts it.
- **UNDO / REDO**: back to the first recorded pass, and forward to the overdubs again. Dubbing after UNDO starts a new overdub layer on the first pass.
- **REV**: plays backwards. **HALF**: half speed, an octave down.
- LEDs: red = recording, amber = overdubbing, green = playing, white = stopped.
- Up to 30 s, stereo. The seams and every switch are crossfaded, so nothing clicks.
- The delay keeps running under the loop (the looper works whether the effect is on or off).
- Holding STOP for 1 s also goes back to the normal footswitches (the loop stops first, since it is a STOP press). The LOOPER button switches back without stopping.
- **The loop is not saved with the set.**

## Presets
| # | Name | Machine |
|---|---|---|
| 0 | Default | Digital |
| 1 | Clean Slap | Digital |
| 2 | Analog Voiced | Digital |
| 3 | Dotted Eighths (synced) | Digital |
| 4 | Worn Echo | Tape |
| 5 | Fresh Tape Slap | Tape |
| 6 | Runaway Tape | Tape |
| 7 | Bucket Classic | Bucket |
| 8 | Bucket Grime | Bucket |
| 9 | Clean Bucket | Bucket |
| 10 | Rhythm Pair | Dual |
| 11 | Wide Parallel | Dual |
| 12 | Ping-Pong | Pattern |
| 13 | Small Room | Pattern |
| 14 | Backwards Lead | Reverse |
| 15 | Fifth Shards | Ice |
| 16 | Octave Shimmer | Ice |
| 17 | Ducked Solo | Duck |
| 18 | Last Note Only | Duck |
| 19 | Swell Pads | Swell |
| 20 | Trem Chop | Trem |
| 21 | Vowel Repeats | Filter |
| 22 | Radio Echo | Lo-Fi |
| 23 | Crush Chorus | Lo-Fi |

These are starting points. A preset sets everything except the GLOBALS and the ON/HOLD switches.

## Notes
- **Checked by `erastool --selftest`** (T1–T13), among other things:
  - delay accuracy at 44.1–192 kHz;
  - unity at Repeats 8, and bounded runaways;
  - unity wet level at 1 kHz on every machine;
  - pitch and click checks for Glide, Fade and knob sweeps;
  - click-free machine switching with and without Spillover;
  - the Dual ratios and the Pattern tap tables;
  - Tape's wow and flutter figures and crinkle period;
  - Bucket's aliasing and noise;
  - the looper (bit-exact playback, seams, UNDO/REDO, REV/HALF);
  - all 24 presets, also at Repeats 10, at 44.1, 96 and 192 kHz.

  pluginval passes at strictness 10 with GUI tests.
- **Design choices.** No hardware was available to compare against. The Pattern layouts, the Filter and Grit curves, the Tape and Bucket voicings and all modulation amounts are set from the manual and by ear, so expect to tweak presets after a listening session.
- **CPU.** About 0.4–1.3 % of one core at 48 kHz (`erastool --bench`: 77–270 ns/sample; the heaviest are Pattern 16 with Smear, Reverse and Tape). It briefly doubles while a Spillover tail rings out.
- **Memory.** About 40 MB at 48 kHz (delay buffers plus the looper's 30 s × 2 layers); more at higher sample rates.

## AI assistants (agent control)
Eras Delay can be read and adjusted by an AI assistant (for example Claude Code) through the free HeadIntoSound AI tools (`hisagent`, the "headintosound" MCP server). An assistant can see the plug-ins open in your DAW, read the parameters, the input and output levels and the preset, change parameters, load presets, and play an audio file through a hidden copy of the plug-in to try settings (nothing is played aloud and your recording is never changed). Parameters it sets are outside the plug-in's undo; it tells you what it changed and the values before.

The small **AI** badge in the top-right corner of the window shows what an assistant did a moment ago. Click it to switch **Agent control** off for this instance (the badge is crossed out); the switch is saved with your project. Nothing leaves your computer: the plug-in only answers programs of your own Windows user.
