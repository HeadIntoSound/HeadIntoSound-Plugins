# Quell changelog

## 1.1.0 (2026-12-23)
- Six sensitivity bands (bell, low shelf or high shelf), drawn as points on a curve over the spectrum: drag them for
  frequency and amount, mouse wheel for width, right-click for shape, on and solo. Up makes Quell work harder in that
  region, down eases off (-12 dB leaves it alone). At 0 dB a band changes nothing, so 1.0.0 projects sound the same.
- Band solo: hear only what Quell takes away in one band's region.
- Stereo modes: Mid Only, Side Only, Mid/Side.
- Range: caps the deepest cut.
- Drag the Low and High handles on the display.
- 37 new presets (47 in all), grouped by job: more vocals, guitar and bass, keys and synths, strings and brass, drums, bus and
  master, and utility. The ten 1.0.0 presets keep their names and places.
- Loading a preset now sets everything it does not list back to its default (except Listen and Low latency).
- A larger window (900 x 600) with the selected band's controls in the middle.
- Agent control: status lists the active bands and the stereo mode; agents can set the bands, solo, stereo and range.

## 1.0.0 (2026-12-22)
- First version: a dynamic resonance suppressor, for vocals first.
- Follows the spectrum in fine detail and turns down only the frequencies that stick out of the sound around them, only while they do.
- Depth (how much), Sharpness (narrow or broad cuts), Selectivity (how far a peak must stick out), Attack and Release.
- Low and High set where it works; Tilt asks for more control in the highs than in the lows.
- Soft or Hard character, Listen to the output or only what is removed (Delta), stereo link, mix and output.
- Low-latency mode (about 11 ms instead of 43 ms) for tracking.
- The spectrum display shows the input and the cut hanging from the top.
- Ten presets for vocals, guitars and the mix bus.
- Agent control: agents read the deepest and average cut, the frequencies it cut most and a hint for the next move.
