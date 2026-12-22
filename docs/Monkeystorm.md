# Monkeystorm: user guide

Monkeystorm is a VST3 distortion pedal modelled on a **classic op-amp distortion pedal**: the op-amp gain stage, the silicon diode clipper, the passive Filter and the JFET output buffer, all solved as circuits rather than approximated with EQ. It is the first of the pedal series. Put it **before** an amp plug-in (Ferv 65, Chime 30, Crystal 120); it has no amp or cab of its own.

![editor](img/monkeystorm/monkeystorm.png)

## Install / load in Ableton Live 12
- `tools/install.ps1 -Plugin "Monkeystorm"` (or the release zip's `Install.cmd`), then **Options > Preferences > Plug-Ins > Rescan**. It appears under **Plug-Ins > VST3 > HeadIntoSound > Monkeystorm**.
- Stereo in gives a stereo pedal (each side its own circuit); mono in feeds both outputs.
- Latency: 5 samples at 48 kHz (oversampling). Live compensates automatically. There's no limiter: the amp plug-in after it has one.

## Controls
| Control | What it does |
|---|---|
| **Distortion** | The op-amp's gain, 0 to 67 dB. Above noon it adds gain only below about 1 kHz: the slow op-amp caps the treble, which gives the original its mid-forward, non-fizzy character. At 0 it's a near-clean, slightly mid-pushed boost. |
| **Filter** | A low-pass after the clipper, **clockwise = darker** (as on the pedal). Fully left about 19–32 kHz, noon about 4 kHz, fully right about 500 Hz. Most players live between 9 and 1 o'clock. |
| **Volume** | Output level. Around 6 the distorted output sits at about the same peak level as a single-coil guitar DI. |
| **Footswitch** | Click it to bypass. The LED shows the state. Bypass fades over 10 ms, so it doesn't click. |

Double-click a knob to reset it.

**Presets:** Default, Crunch, Storm, Dimed, Clean Boost, Dark Fuzz. No source documents Alex Turner's settings: he ran two of these pedals (one crunchy, one heavy) into a British valve amp in 2005–06, which is what Crunch and Storm aim at.

## Notes
- The model: an op-amp macromodel (gain-bandwidth 480 kHz, slew 0.18 V/µs, both measured on real vintage op-amp chips), rail saturation at about +3.2 / −3.0 V, silicon signal diodes and the Filter solved together at 8× oversampling.
- Measured: small-signal gain at full Distortion 55.9 / 39.4 / 32.5 dB at 1k / 5k / 10k (calculated: 55.2 / 39.1 / 33.0). Aliasing at full Distortion stays at or below −68 dB, even for a 6 kHz test tone at −6 dBFS.
- Uses about 5 % of one CPU core per channel.

## AI assistants (agent control)
Monkeystorm can be read and adjusted by an AI assistant (for example Claude Code) through the free HeadIntoSound AI tools (`hisagent`, the "headintosound" MCP server). An assistant can see the plug-ins open in your DAW, read the parameters, the input and output levels and the preset, change parameters, load presets, and play an audio file through a hidden copy of the plug-in to try settings (nothing is played aloud and your recording is never changed). Parameters it sets are outside the plug-in's undo; it tells you what it changed and the values before.

The small **AI** badge in the top-right corner of the window shows what an assistant did a moment ago. Click it to switch **Agent control** off for this instance (the badge is crossed out); the switch is saved with your project. Nothing leaves your computer: the plug-in only answers programs of your own Windows user.
