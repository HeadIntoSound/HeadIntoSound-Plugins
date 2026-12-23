# Sibil changelog

## 1.0.0 (2026-12-22)
- First version: a vocal de-esser.
- Split mode turns down only the S range (Frequency to Top); Wide turns down the whole voice.
- Relative detection compares the S range with the whole voice, so it keeps working when the singer gets louder or quieter; Absolute uses a fixed level.
- Background sound more than 30 dB under the voice is never read as an S.
- Look-ahead (2 ms) so the reduction is in place when the S starts; off for recording.
- Listen to the output, the S range alone, or what is being removed.
- Stereo link, output gain, ten presets for common voices.
- Agent control: agents read how many Ss were caught, how much was taken off, where the Ss sit and a hint for the next move.
