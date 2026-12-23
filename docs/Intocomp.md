# intocomp

A studio compressor with four characters in one window. It is made for vocals first, and works on bass, guitar and drums too. A compressor turns the loud moments down, so the whole performance can sit louder and steadier in the mix.

![Glow](img/intocomp/intocomp_glow.png)

## Quick start on a vocal
1. Put intocomp after the pitch editor and before the de-esser.
2. Play the loudest part. Turn **Input Trim** until the **IN** meter peaks near **-10 dBFS**. The presets expect that level.
3. Pick a preset. **Vocal Gentle Leveling** is the safe start, **Vocal Smooth Lead** and **Vocal Tube Classic** hold the voice more firmly.
4. Watch the needle on the loud phrases: 2 to 7 dB is usual for a voice. It should come back towards 0 in the pauses.
5. Switch **On** off and on to compare. Set **Output Trim** so both are equally loud, otherwise the louder one always seems better.

## The four models
| Model | Character | Good for |
|---|---|---|
| **Glow** | Tube optical leveler: slow, round, warm | evening out phrases of a sung lead, bass |
| **Snap** | FET limiter: very fast and forward | rock and rap vocals, sudden peaks, drums |
| **Velvet** | Tube vocal compressor with full control of timing | most voices, when you want to set the timing yourself |
| **Halo** | Modern optical: clean and open | pop vocals, quiet singing, acoustic guitar |

Each model keeps its own settings when you switch, so you can compare them.

A classic chain is two compressors in a row, each doing a little: **Vocal Peak Catcher** first, then a Glow or Velvet preset.

## Controls of each model
**Glow**
- **Peak Reduction**: how much it compresses. **Gain**: brings the level back up.
- **Compress / Limit**: gentle, or firmer on loud notes.

**Snap**
- **Input** drives the signal into a fixed threshold: more input, more compression. **Output** brings the level back down.
- **Attack** and **Release**: from 1 (slowest) to **7 (fastest)**. A slower attack lets the start of words through.
- **4, 8, 12, 20**: the ratio. **All**: every button in, for a crushed, dirty sound. Best with Mix below 40 %.

**Velvet**
- **Threshold**: where it starts. **Ratio**: how firmly it holds. **Gain**: level after it.
- **Attack** and **Release** in milliseconds.
- **Fixed**: its own fast timing. **Manual**: your Attack and Release. **Fix/Man**: fast on short peaks, your Release after longer loud passages.

**Halo**
- **Peak Reduction**, **Gain** and **Compress / Limit** as in Glow.
- **Emphasis**: makes it react more to the highs than the lows, which also calms harsh words a little.
- **Fast, Medium, Slow**: how quickly it lets go.

## Controls for all models
- **Input Trim**: level going in. Presets leave it alone, because it belongs to your recording.
- **Low Cut (side-chain)**: the compressor ignores lows below this, so plosives and rumble do not pull the voice down. The sound itself is not filtered.
- **Color**: the tube or transistor tone. 0 % is clean, 100 % is as measured on the hardware type, more is dirtier.
- **Mix**: blends the untouched signal in (parallel compression).
- **Output Trim**: final level, for the whole blend.
- **Link**: both sides of a stereo track are turned down together, so the image stays put.

## Presets
Thirteen for vocals (lead, rock, rap, whisper, backing, spoken word, parallel), then bass, acoustic guitar, snare, drum room, bus, and **Color Only** (tone without compression). Hover over the preset menu to read what each is for.

## With an AI agent
Click the **AI** badge to allow or block agents. An agent can load presets, set every control, and read how much intocomp compresses on the loud parts, on average and at most, with a hint for the next move. It can also try settings on an audio file without a DAW.

## Good to know
- The reduction meter and the ten-second history below it show how much is taken off, not the level.
- It adds a very small delay, which your DAW compensates.
