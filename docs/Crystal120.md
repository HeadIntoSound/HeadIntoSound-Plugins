# Crystal 120: user guide

Crystal 120 is a stereo VST3 amp plug-in modelled on a **solid-state stereo chorus amp** (5th edition / current circuit).

![editor](img/crystal120/editor.png)

## Install / load in Ableton Live 12
- Installed to `C:\Program Files\Common Files\VST3\Crystal 120.vst3`.
- In Live, open **Options > Preferences > Plug-Ins** and click **Rescan**. It appears under **Plug-Ins > VST3 > HeadIntoSound > Crystal 120**.
- Put it on a **stereo** audio track:
  - Set the input to your audio interface's guitar input, with Monitor **In**.
  - The chorus only happens in stereo: L is the dry speaker and R is the chorus speaker, just like the real amp. On a mono track, set **Output Mode** to Mono.
- The plug-in adds 3–4 samples of latency, plus about 1.5 ms (72 samples at 48 kHz) while the **Limiter** is on. Live compensates for it automatically.
- Standalone app: Start menu > **Crystal 120**.

## Input level
- Same convention as Chime 30: 0 dBFS = 0.5 V at the guitar jack.
- Set the interface gain so hard strums peak around **−12 to −6 dBFS** on the **IN** meter. Use the **INPUT** knob for anything else.
- The amp is very clean: at VOLUME 10 a normal pick attack already drives the power amps to full power, which is where it starts to clip. Up to about VOLUME 5 it stays clean.

## Controls
| Control | What it does |
|---|---|
| **Channel** (top bar) | Channel 1 (dry, no effects), Channel 2 (effects), or **Both**: a Y-cable into both inputs, mixed. |
| **BRI** | Bright switch. Adds sparkle at low volume settings and does nothing at VOLUME 10. |
| **Volume** | Channel volume: a 1 M linear pot, so it is gentler than Chime 30's. |
| **Treble / Middle / Bass** | Exact model of the amp's tone stacks. CH1 and CH2 differ slightly. |
| **Distortion** (CH2) | The amp's built-in distortion stage. **OFF** at zero. It is fizzy and, on the real amp, much louder than clean. With **Auto Level** on (the default) the plug-in turns it back down to about the clean level. |
| **Reverb** (CH2) | Three-spring tank, short and dense, about 2 s decay. |
| **Speed / Depth** | Vibrato rate (0.57–4.4 Hz) and depth. Chorus mode ignores them, because the amp's chorus is fixed. |
| **Mode lever** | **VIB / OFF / CHORUS**. In both effect modes, R carries only the wet (delayed) signal, and the chorus forms when the two speakers mix in the room or in your headphones. |
| **Footswitches** | Chorus/Vib, Reverb, Distortion. Same function as the rear footswitch jacks, and they fade smoothly. |
| **Input Jack** | High or Low (−9.5 dB, for hot pickups). |
| **Cabinet** | 2x12 Close, 2x12 Far (less bass, more bite), Off (DI), or **User IR** (*Load IR...*; a stereo IR maps L/R to the two speakers). |
| **Output Mode** | **Stereo**: the two speakers hard-panned. **Headphone Room**: some of each speaker reaches the other ear, more like standing in front of the amp. **Mono**: L+R, which combs like the amp's mono line out. |
| **Gate / Output** | Input noise gate (fully left = Off) and final level trim. |
| **Auto Level** | On by default. Cancels the distortion's loudness jump: the Distortion knob and footswitch change the tone, not the level, which lands within about ±2–3 dB of clean depending on what you play. No added latency. Turn it off for the real amp's level jump. With Channel **Both**, it also turns CH1 down while the distortion is on. Presets don't change it. |
| **Limiter** | On by default. A transparent look-ahead limiter after the Output knob keeps peaks at or below −1 dBFS, so the output never clips. It adds about 1.5 ms of latency. Turn it off when you want the lowest latency (for example while tracking); the plug-in then reports the shorter latency to Live. Switching it causes a 10 ms dip. Presets don't change it. |

Double-click any knob to reset it. Presets (top bar): Default, Rehearsal Room Clean, Pedal Platform (CH1, flat, for your drive pedals), Synchronicity, Cold Wash, Metal Clean, Jangle Blend (both channels, vibrato), Factory Fuzz, King Vibe.

## What's modelled
- **Preamp:** input FET stage, the exact tone stacks of both channels, volume and bright networks, the gain stages and their clipping rails, and the CH2 distortion circuit (gain, voicing and diode clamp).
- **Chorus/vibrato:** 1024-stage bucket-brigade delay with its clock and triangle LFO. The delay follows the real BBD law, with the pre/de-emphasis and the anti-aliasing filters of the circuit. Delay range 1.5–6.4 ms; chorus rate 0.574 Hz.
- **Reverb:** a three-spring tank built from dispersive allpass chains, which gives the chirpy "boing". It feeds both speakers.
- **Power amps:** two independent 60 W solid-state amps, clean until they hit the rails.
- **Speakers:** the cab voicing is fitted to measured impulse responses of the real amp. The two speakers are slightly different.
- **Oversampling:** everything up to the power amps runs at 4x (≥176 kHz).

## Known limits / next steps
- The reverb tank parameters are estimated, because no measured impulse response of this exact tank was found. They are worth tuning by ear.
- A 1979 "4th edition" mode, vibrato tempo sync and supply sag are planned for v2.
- For the most realistic speaker sound, load IRs captured from this type of amp (free packs exist).

## AI assistants (agent control)
Crystal 120 can be read and adjusted by an AI assistant (for example Claude Code) through the free HeadIntoSound AI tools (`hisagent`, the "headintosound" MCP server). An assistant can see the plug-ins open in your DAW, read the parameters, the input and output levels and the preset, change parameters, load presets, and play an audio file through a hidden copy of the plug-in to try settings (nothing is played aloud and your recording is never changed). Parameters it sets are outside the plug-in's undo; it tells you what it changed and the values before.

The small **AI** badge in the top-right corner of the window shows what an assistant did a moment ago. Click it to switch **Agent control** off for this instance (the badge is crossed out); the switch is saved with your project. Nothing leaves your computer: the plug-in only answers programs of your own Windows user.
