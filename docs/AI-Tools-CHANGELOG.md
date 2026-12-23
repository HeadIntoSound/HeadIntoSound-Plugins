# hisagent changelog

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
