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
5. If one region needs more or less control, drag a band point there (see below).

## The band display
The display shows the input spectrum, the cut hanging from the top, the Low/High range (green handles) and a white
curve with six numbered points: the **bands**. A band tells Quell to work harder (point above the dotted line) or to
ease off (below it) in its region. On the line a band changes nothing.
- **Drag a point**: left/right sets its frequency, up/down its amount (-12 to +12 dB). Shift: amount only; Ctrl: frequency only.
- **Mouse wheel** on a point: its width (in octaves).
- **Double-click** a point: amount and width back to the start.
- **Right-click** a point: its shape (Bell, Low Shelf, High Shelf), On, and **Solo**.
- **Drag the green handles** to move Low and High.

**+** lowers the threshold and deepens the cut in that region; **-** eases off, and **-12 dB** leaves the region
alone. So a band can aim Quell at one problem ("harsh around 3 kHz": a bell at 3 kHz, +4 dB) or protect the body of
a sound (a low shelf at -6 dB under 150 Hz).

**Solo** plays only what Quell takes away in that band's region, so you can hear what the band does. Turn it off before you go on.

The panel in the middle shows the selected band (click a point or its number): frequency, amount, width, shape, on, solo and reset.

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
- **Range**: the deepest any frequency may go (24 dB at most). Lower it for a gentler, safer treatment of a full mix.
- **Stereo**: **Stereo** works on both channels; **Mid Only** only on the centre (vocal, bass, kick of a mix), **Side Only** only on the sides (harsh cymbals and wide guitars), **Mid/Side** on both, each on its own.
- **Stereo link**: both channels get the same cuts (in Stereo mode).
- **Low latency**: about 11 ms of delay instead of 43 ms, for recording. It is a little less precise in the lows.

## Presets
Grouped by job in the preset menu: General, Vocals (female, male, nasal, rap, backing, room ring, podcast), Guitar & Bass,
Keys & Synths, Strings & Brass, Drums (overheads, cymbals, snare and tom ring, kick, room, bus), Bus & Master (gentle,
bright, harsh mix, low-mid mud, side harshness, centre harshness) and Utility (dialog, loops, narrow rings, broad smoothing).
A preset sets everything except Listen and Low latency.

## With an AI agent
Click the AI badge to allow or block agents. An agent can load presets, set the controls and read what Quell did since
it last looked: the deepest cut, the average cut, which frequencies it worked on most, the active bands, and a hint for what to change.
It can also move the bands for you ("less harsh around 3k but keep the warmth").
