# Quell

A resonance suppressor: it listens across the whole spectrum and turns down harsh, ringing frequencies (nasal honk,
boxy mids, piercing 2-5 kHz, whistling highs) only at the moments they stick out, then lets them back. Unlike an EQ cut,
the rest of the time the sound is untouched.

![Quell](img/quell/quell.png)

## Quick start
1. Put Quell on the vocal track after the de-esser (Notewright -> compressor -> Sibil -> Quell).
2. Pick a preset: **Vocal Smooth** for overall polish, **Vocal Harshness** for a piercing voice, **Vocal Boxy Mids** or **Vocal Air Tamer**.
3. Play the vocal. The red shape hanging from the top of the display is what is being cut, at which frequencies.
4. Set **Listen** to **Delta** for a moment: you hear only what is removed. It should sound like thin, harsh rings, not like the voice. If it sounds like the voice, lower **Depth** or raise **Selectivity**.

## Controls
- **Depth**: how much it cuts. 2-3 is a light polish, 5 moderate, 10 and up firm.
- **Sharpness**: narrow cuts (high) or broad ones (low).
- **Selectivity**: how far a frequency must stick out before it is touched. Higher leaves more alone.
- **Attack** and **Release**: how fast cuts come and go.
- **Low** and **High**: the range it works in (the shaded parts of the display are left alone).
- **Tilt**: more control in the highs (positive) or the lows (negative).
- **Character**: **Soft** eases in; **Hard** grabs firmly.
- **Listen**: the output, or only what is removed (**Delta**).
- **Mix**: blends in the untreated sound. **Output**: level after Quell.
- **Stereo link**: both channels get the same cuts.
- **Low latency**: about 11 ms of delay instead of 43 ms, for recording. It is a little less precise in the lows.

## With an AI agent
Click the AI badge to allow or block agents. An agent can load presets, set the controls and read what Quell did since
it last looked: the deepest cut, the average cut, which frequencies it worked on most, and a hint for what to change.
