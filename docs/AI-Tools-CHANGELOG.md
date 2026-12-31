# hisagent changelog

## 1.4.0 (2026-12-31)

- Knows Last Tone 1.1.0. `rig` can now compare up to four sounds while the player plays (`audition`, `hear`, `pick` with `because`), learn a song from the sidechain and match against it (`learn_reference`, `match: "sidechain"`), learn the player's guitar (`learn_guitar`), load an impulse response into the cabinet (`impulse`), and list what the player picked before (`list: "choices"`).
- Last Tone's status names one word slider to move next and by how much, and says how sure a match is.

## 1.3.0 (2026-12-30)

- Knows Last Tone, the whole guitar rig: its status (style, chain, macros, measurements against the style's targets, a hint), presets and `process`.
- New tool `rig` for Last Tone: load a style, change the chain, move the word macros, set single controls, try several sounds offline on what was just played, calibrate the input, match a reference recording, A/B, undo, save.

## 1.2.1 (2026-12-23)

- Knows Quell 1.1.0: its sensitivity bands, band solo, the Mid/Side modes, range and the new presets.

## 1.2.0 (2026-12-22)

- Works with the new vocal plug-ins: intocomp (compressor), Sibil (de-esser) and Quell (resonance suppressor). Each one's status says what it did since the last status (gain reduction, Ss caught, frequencies cut) with a hint for the next move.
- `process`: `set` takes the parameter ids that `params` lists, and option numbers; anything else is an error. Two `process` calls at once no longer clash.
- `process` returns the plug-in's own measurements (`plugin_report`) when it has them.

## 1.1.0 (2026-12-22)

- Works with every HeadIntoSound amp, pedal and the limiter, not only Spectral Mender: status (levels, preset), params, presets, look.
- New tool `presets`: list or load a plug-in's factory presets.
- New tool `process`: render an audio file through a plug-in offline (the open instance's settings, or a product with a preset and parameter values), with loudness before and after.
- Finds per-user VST3 installs (`%LOCALAPPDATA%\Programs\Common\VST3`).

## 1.0.0

- First release with Spectral Mender 1.1.0.
