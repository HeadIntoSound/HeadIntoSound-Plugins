# Sibil

A de-esser for vocals: it turns down the sharp "s", "sh", "t" and "ch" sounds and leaves the rest of the voice alone.

![Sibil](img/sibil/sibil.png)

## Quick start
1. Put Sibil on the vocal track, after the pitch editor and the compressor.
2. Pick a preset close to the voice: **Male Vocal**, **Female Vocal**, **Rap / Spoken** or **Default**.
3. Play the vocal. The **S LEVEL** meter jumps on every S; the white line is the threshold. Each time it crosses, **REDUCTION** shows how much was taken off.
4. Too sharp still? Lower **Threshold** 1 to 2 dB. Sounds like a lisp? Raise it, or lower **Range**.

## Controls
- **Threshold**: where Ss start to be turned down. With Relative detection it is how much the S range stands out against the whole voice, so it holds when the singer gets louder or quieter.
- **Range**: the most it takes off (dB).
- **Frequency** and **Top**: the S range. Ss sit lower in deep voices (from about 4 kHz) and higher in bright ones (from about 6.5 kHz). Use Listen > Sibilance to hear the range.
- **Attack** and **Release**: how fast it grabs and lets go. Defaults suit most voices.
- **Output**: level after the de-esser.
- **Mode**: **Split** turns down only the S range (transparent); **Wide** turns down the whole voice for the length of the S.
- **Detection**: **Relative** (recommended) or **Absolute** (a fixed level in dBFS).
- **Listen**: the output, the S range alone, or only what is removed (to check it takes Ss and nothing else).
- **Look-ahead**: 2 ms of delay so the reduction is in place when the S begins. Turn it off while recording.
- **Stereo link**: both channels are turned down together.

## With an AI agent
Click the AI badge to allow or block agents. An agent can load presets, set the controls and read what Sibil did since it last looked: how many Ss it caught, how much it took off, where the Ss sit, and a hint for what to change next.
