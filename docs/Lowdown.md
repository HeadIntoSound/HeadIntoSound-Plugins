# Lowdown: user guide

Lowdown is a mono VST3 bass amp. It was built for a passive two-single-coil bass to get **forward, growling mids while keeping the low end chunky**. It has three voices, and the panel labels change with the voice:

| Voice | Inspired by | Character |
|---|---|---|
| **Classic 300** | 300 W all-tube head into an 8x10 | Big and punchy. 5-way Mid frequency, growl when Gain passes ~6 |
| **Flip 15** | Small 2x6L6 flip-top combo with a 15" | Round, warm, thumpy. Softer power stage with more sag; breaks up earlier on Volume |
| **Grind** | Modern solid-state bass drive | Clean path + drive path with **Blend**; Grunt / Attack shape what goes into the drive |

![editor (Classic)](img/lowdown/lowdown_classic.png)

## Install / load in Ableton Live 12
- Install: unzip the release, close Live and double-click `Install.cmd`. Then **Options > Preferences > Plug-Ins > Rescan**. It shows up under **VST3 > HeadIntoSound > Lowdown**.
- Put it on an audio track with the bass input and Monitor **In**. Turn **off** your interface's Direct Monitor.
- Latency: 4 samples, plus ~1.5 ms while the **Limiter** is on.

## Input level
- 0 dBFS = 0.5 V at the jack, the same as the guitar amps. A passive bass peaks around **−10 to −4 dBFS** on the IN meter with the interface gain low. Use **INPUT** to trim.
- Gain staging was calibrated on a 0.3 V-peak bass signal: Classic and Flip start to grit up around **Gain 6**, and Default (Gain 4.5) is clean with some warmth.

## The quick recipe for "mids forward, lows chunky"
1. Start with **Default** (Classic 300, 8x10, Mid 6.5 @ 800 Hz, Bass 6, 20 % DI).
2. For more growl, raise **Gain** to 6–7 and turn **Clean Lows** on (100–150 Hz). The mids break up while everything below the crossover stays clean and full.
3. Pick where the mids push: **450 Hz** for thick and woody, **800 Hz** for growl, **1.6 kHz** for bridge-pickup bark and clank.
4. If the low end gets wooly in a mix, go to Bass 5 and keep **DI Blend** at 15–30 %. The clean DI is time-aligned with the amp (no phasing).

## Controls
| Control | What it does |
|---|---|
| **Voice** | Classic 300 / Flip 15 / Grind. Switching fades out and in over ~10 ms. |
| **Comp** | One-knob compressor before the amp (2:1 → 5:1, 20 ms attack, 120 ms release, auto make-up). Evens out fingerstyle. |
| **Gain / Drive** | Preamp gain (tube voices) or drive amount (Grind). |
| **Bass / Mid / Treble** | 5 = flat. The ranges follow each voice (Classic: Bass 60 Hz ±15, Treble 4 kHz ±15, Mid ±12). |
| **Mid Frequency** | 220 / 450 / 800 / 1.6k / 3k Hz: where the Mid knob works. |
| **Deep / Grunt** | Classic: +3 dB at 40 Hz with a −9 dB scoop at 500 Hz (the classic "scooped" switch; it works *against* forward mids). Flip: +4 dB at 70 Hz. Grind: feeds more low mids into the drive. |
| **Bright / Attack** | Tube voices: top-end lift for string definition. Grind: feeds more highs into the drive (bite, clank). |
| **Volume / Level** | Tube voices: power-stage drive. Above ~6 the power tubes compress and growl (Flip more than Classic). Grind: output level. |
| **Blend** | Grind only: clean (0) to drive (10). |
| **Clean Lows + Freq** | Splits at 60–400 Hz with a phase-coherent crossover. Below the split the signal stays clean and full (a linear copy of the same chain); only the band above is driven. |
| **DI Blend** | Mixes in the clean, time-aligned DI (after Comp) at a level matched to the amp. |
| **Cab** | Off (DI) / 8x10 / 1x15 / 4x10 Horn / 2x12 / User IR. **Load IR...** takes any WAV/AIFF/FLAC IR. |
| **Input / Gate / Output** | Trim, noise gate (left = off; 80 ms hold so notes ring), output level. |
| **Input Ch** | Left / Right / Left + Right of a stereo track. |
| **Auto Level** | Keeps loudness about steady when you turn up Gain / Volume / Blend. It only turns down, never up. Off = classic amp behaviour. |
| **Limiter** | −1 dBFS safety limiter on the output. |

## Presets
Default, Rock Growl, Round Sixties, Finger Punch, Bridge Pickup Bark, Flip-Top Thump, Modern Grind, Fuzz Wall, Amp + DI. Presets set every tone control and leave Input, Gate, Output, Auto Level and Limiter alone.

## Notes
- The amp and cab voicings come from published schematics, manuals and cabinet specs. They have **not** been compared with the real amps yet; they are tuned by ear.
- Lowdown is not affiliated with any amp maker. The names in the research notes only describe the reference circuits.

## AI assistants (agent control)
Lowdown can be read and adjusted by an AI assistant (for example Claude Code) through the free HeadIntoSound AI tools (`hisagent`, the "headintosound" MCP server). An assistant can see the plug-ins open in your DAW, read the parameters, the input and output levels and the preset, change parameters, load presets, and play an audio file through a hidden copy of the plug-in to try settings (nothing is played aloud and your recording is never changed). Parameters it sets are outside the plug-in's undo; it tells you what it changed and the values before.

The small **AI** badge in the top-right corner of the window shows what an assistant did a moment ago. Click it to switch **Agent control** off for this instance (the badge is crossed out); the switch is saved with your project. Nothing leaves your computer: the plug-in only answers programs of your own Windows user.
