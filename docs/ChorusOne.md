# Chorus One: user guide

Chorus One is a VST3 chorus / vibrato pedal modelled on a **vintage BBD chorus ensemble** (1976), built from its factory schematics. It covers the gritty input preamp, the 512-stage bucket-brigade delay with its pre-emphasis and reconstruction filters, the triangle chorus LFO, the separate sine vibrato oscillator and the passive M/N output network. Put it before or after an amp plug-in.

![editor](img/chorusone/chorusone.png)

## Install / load in Ableton Live 12
- `tools/install.ps1 -Plugin "Chorus One"` (or the release zip's `Install.cmd`), then **Options > Preferences > Plug-Ins > Rescan**. It appears under **Plug-Ins > VST3 > HeadIntoSound > Chorus One**.
- It takes the first input channel (your guitar) and has two outputs. Use a stereo track for the **Stereo** output mode.
- Latency: 4 samples at 48 kHz. There's no limiter.

## Controls
| Control | What it does |
|---|---|
| **Level** | Drive into the preamp. Above about 8, hard playing pushes the preamp into its rails: that's the famous grit of the original. The **PEAK** LED lights as you get close. The output is level-compensated, so turning Level up adds grit, not volume. |
| **Chorus Intensity** | On the original unit this is the chorus **speed** (0.4–3 Hz); the depth is fixed, as on the real unit. Faster also sounds deeper, because the pitch swing grows with speed. |
| **Vibrato Depth / Rate** | The vibrato's own oscillator, 3.2–9.2 Hz. Depth also moves the centre delay, as in the circuit. The pitch swing stays about the same at every rate. |
| **Effect** (footswitch) | Effect on/off. Off is **not** a true bypass: the signal still goes through the preamp, as on the original. |
| **Chorus / Vibrato** (footswitch) | Mode. The LED next to it is red for Chorus, green for Vibrato. |
| **Input** Low / High | High adds the original's one-transistor mic preamp (×10, clips asymmetrically): rougher, earlier grit. Turn Level down when using it. |
| **Output** | **Mono**: the M jack alone, dry and wet mixed on both channels (the default, and what you hear from one amp). **Stereo**: left = dry, right = wet only, the original's wide two-amp setup. **Wet**: wet only on both channels. |
| **Trim** | Output trim, −18 to +12 dB. |

As on the original, **Vibrato with Output Mono is really a deep, fast chorus**, because the dry signal is mixed in. For true pitch vibrato, choose Output **Wet** (or Stereo and listen to the right side).

**Presets:** Default, Slow Shimmer, Fast Chorus, Hot Preamp Chorus, Warble Vibrato, Rotary-ish, Preamp Only, High Input Grit. These are starting points; no documented artist settings exist.

## Notes
- Measured against the circuit calculations: the wet path is −3.0 dB at 5 kHz and −14.7 dB at 10 kHz (calculated −3.0 / −14.4). The chorus sweeps 3–5 ms; vibrato goes up to 3–7 ms at full Depth, as measured on a real unit.
- Not modelled: the BBD's hiss and clock whine (so its noise gate isn't needed either), and the pickup loading of the Low input's 50k pot.
- The delay range is the least certain number (the schematic's clock note reads two ways); it's set from an owner's measurement.
- About 2 % of one CPU core.

## AI assistants (agent control)
Chorus One can be read and adjusted by an AI assistant (for example Claude Code) through the free HeadIntoSound AI tools (`hisagent`, the "headintosound" MCP server). An assistant can see the plug-ins open in your DAW, read the parameters, the input and output levels and the preset, change parameters, load presets, and play an audio file through a hidden copy of the plug-in to try settings (nothing is played aloud and your recording is never changed). Parameters it sets are outside the plug-in's undo; it tells you what it changed and the values before.

The small **AI** badge in the top-right corner of the window shows what an assistant did a moment ago. Click it to switch **Agent control** off for this instance (the badge is crossed out); the switch is saved with your project. Nothing leaves your computer: the plug-in only answers programs of your own Windows user.
