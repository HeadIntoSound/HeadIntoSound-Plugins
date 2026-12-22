# Ultralimit: user guide

Ultralimit is a true-peak mastering limiter for the master bus, the last plug-in in the chain. It is modelled on a **modern mastering maximizer** (Threshold/Ceiling maximizer, modes, a clipper in front of the limiter, upward compression, Gain Match, Delta and a loudness panel). The original's algorithms are proprietary, so Ultralimit recreates the documented behaviour, not its code. Its own additions are marked *(plug-in)*.

![Classic view](img/ultralimit/ultralimit.png)

## Install / load in Ableton Live 12
- `tools/install.ps1 -Plugin "Ultralimit"` (or the release zip's `Install.cmd`), then **Options > Preferences > Plug-Ins > Rescan**. It appears under **Plug-Ins > VST3 > HeadIntoSound > Ultralimit**.
- Mono or stereo. On a mono track the Link knob is hidden.
- **Latency** (shown in the top bar, compensated by Live):
  - **Mastering**: about 6.2 ms at 48 kHz (298 samples).
  - **Low Latency**: about 1.1 ms (52 samples), for overdubbing on a nearly finished production.
  - Switching Quality changes the latency, with a short fade. Presets never change it.
- With Threshold 0, Ceiling 0, Upward 0, dither off and Gain Match off, nothing that stays under the ceiling is touched. The output is the input, delayed, bit for bit.
- The editor scales from 75 % to 150 %: drag its corner.

## How it works in one line
**Threshold** drives the signal into the limiter (makeup = Ceiling − Threshold). **Ceiling** is the highest level that can come out, measured as true peak when **True Peak** is on. **Mode** chooses how the gain reduction sounds.

## Top bar
| Control | What it does |
|---|---|
| **Classic / Graph** | Two views of the left half: classic meters and faders, or a scrolling history. The right half and the bottom strip are the same in both. |
| **Quality** | **Mastering** (default) uses linear-phase filters, 8x true-peak detection and the full look-ahead. **Low Latency** uses minimum-phase filters, a shorter look-ahead and 4x detection. The ceiling holds in both. Low Latency is slightly less transparent when driven hard. Global: not stored in presets. |
| **Latency** | The current plug-in latency in ms. |
| **Preset menu** | Factory presets (below). |

## Levels (Classic view)
| Control | What it does |
|---|---|
| **IN / OUT meters** | Peak meters with a peak-hold line. The readouts show the held peak. |
| **Threshold** | 0 to −30 dB. Lower = louder: everything above it is limited, and makeup brings the result up to the ceiling. Double-click to reset. |
| **Ceiling** | 0 to −30 dB(TP). Default **0.0 dBTP**. For streaming, **−1.0 dBTP** is the usual choice (major streaming services and AES TD1008 ask for it). Some services ask for **−2 dBTP** on masters louder than −14 LUFS. Greyed while Gain Match is Static. |
| **Link button** (between the faders) | When lit, dragging either fader moves both together, keeping their offset (they stop when one reaches its end). Classic view only. |
| **ATTEN** | Gain reduction, with a hold readout below it. Click the meter to reset the hold. |
| **makeup** | Ceiling − Threshold, the gain applied before limiting. |

## Graph view
![Graph view](img/ultralimit/ultralimit_graph.png)

- The history spans **5 / 10 / 20 s**.
- Traces:
  - **cyan**: input level;
  - **blue**: output level;
  - **red**: attenuation, drawn down from the top;
  - **yellow**: upward lift, drawn up from the bottom.
- Lines: the dashed line is the ceiling; the green dotted line is the loudness target.
- The **THR / CEIL / UP** faders at the right are scaled for fine moves near 0 dB.
- Click the graph to reset the GR hold.

## Mode and character
| Mode | Sound | Use it for |
|---|---|---|
| **Modern** (default) | Balanced and punchy. Adaptive release and a gentle clipper. | Most masters. |
| **Smooth** | Rounder and relaxed. Slower release, softer clipper. | Acoustic, ballads, dense mixes that shouldn't pump. |
| **Aggressive** | Loud and forward. Fast release and a harder clipper; gritty when pushed. | EDM, rock, club masters. |
| **Safe** | No clipper and a slow, careful release. No audible distortion even at heavy gain reduction. | Classical, jazz, broadcast, or when in doubt. |
| **Classic** | The classic brickwall maximizer: short look-ahead, fast release, no clipper. Bass gets crunchy when pushed, on purpose. Still true-peak exact. | That old maximizer sound. |

Switching modes while playing is click-free.

| Knob | What it does |
|---|---|
| **Release** | ×0.10 to ×10.00 on the mode's release. The release always adapts to the material (crest factor and bass content); this scales it. Lower is louder and denser, higher is more open. |
| **Clip** | ×0.10 (off) to ×10.00: how much of the hottest peaks the clipper shaves off before the limiter. More clip = less limiter pumping, more edge. Greyed in Safe and Classic (no clipper). The CLIP lights show when it works. |
| **Upward** | 0 to 10: lifts quiet passages (detail and density), linked across channels and gated so noise floors and fade-outs aren't raised. **Caveat:** it raises integrated loudness. After streaming normalisation the whole track is turned down, so the loud parts end up quieter. Treat it as a density control, not free loudness. Start around 2 to 4. |
| **Link** | 0 to 100 % stereo link of the limiter. 100 % keeps the stereo image steady. Lower values let each side limit on its own: louder and wider, but the image can shift. The clipper is always per channel. |
| **TRUE PEAK** | On (default): the ceiling is in dBTP, inter-sample peaks included. Off: sample peak (dBFS). The OVER lights flash if the output ever passes the ceiling (they shouldn't). |

## Loudness panel *(plug-in)*
- **What it shows**, EBU R 128 / BS.1770:
  - **Momentary** (0.4 s), **Short Term** (3 s), **Integrated** (with the distance to the target);
  - **Range** (LRA, marked unstable for the first minute), **True Peak** max;
  - **PLR** (true peak − integrated), **Max M** and **Max S**.
- **Source In / Out:** meter the plug-in's input or its output. Both always run, so switching keeps the history.
- **Target** (used for the target line and the "(+x LU)" note):
  - −14 LUFS Streaming;
  - −16 streaming (some services) / podcast;
  - −23 EBU R 128;
  - −9 Club;
  - Custom.
- **Pause / reset** act on Integrated, Range and the maxima together. Play the whole song from the start after a reset for a correct Integrated.

## Bottom strip
| Control | What it does |
|---|---|
| **Quantize** | Off (default), 24, 22, 20, 18, 16 bit. Use it only when this is the final bounce at that word length (16 bit for CD). Leave it Off when Live renders at 24 or 32 bit float, or when something comes after Ultralimit. |
| **Dither** | **Clean**: TPDF, no distortion, the safe choice. **Low Noise**: about 3 dB less noise, slight low-level distortion, and it mutes on digital silence. |
| **Shaping** | None, Moderate, Normal (default), Ultra: moves dither noise to frequencies where it's less audible. Stronger shaping = quieter hiss, more noise above 15 kHz. Not available at 176.4 kHz and above. |
| **Gain Match** | **Off**. **Static**: removes the makeup, so Threshold changes don't change the level; compare the processing at equal gain. **Loudness** *(plug-in)*: turns the output down to the input's short-term loudness (it only ever turns down, adapting over about a second), for an honest A/B of the limited and unlimited sound. Global: never stored in presets. **Set it back to Off before bouncing.** |
| **DELTA** | Plays what the limiter removes (dry − wet, at the dry's level), with a red banner. Silent when nothing is limited. With Upward, delta also contains the lift, inverted. In Low Latency the null is approximate while the clipper works (its filters aren't linear phase). Global; turn it off before bouncing. |

## Presets
| Preset | Mode | Settings |
|---|---|---|
| **Default** | Modern | Threshold 0, Ceiling 0.0 dBTP |
| **Transparent Master** | Safe | −3 / −1.0 |
| **Streaming Master** | Modern | −6 / −1.0 |
| **Loud Streaming** | Modern | −9 / −2.0, Clip ×1.5 |
| **Club Hot** | Aggressive | −10 / −0.3, Clip ×2, Release ×0.7 |
| **Gentle Glue** | Smooth | −3 / −1.0, Release ×2 |
| **Classic Maximizer** | Classic | −6 / −0.3 |
| **Dense and Detailed** | Modern | −5 / −1.0, Upward 4 |
| **Punchy Drum Bus** | Aggressive | −4 / −1.0, Clip ×3, Link 70 % |
| **Wide Mix** | Modern | −6 / −1.0, Link 60 % |
| **Broadcast Safe** | Safe | −2 / −1.0, Release ×1.5 |
| **CD 16-bit** | Modern | −6 / −0.3, 16 bit Clean, Normal shaping |
| **24-bit Delivery** | Modern | −6 / −1.0, 24 bit Clean, no shaping |

A preset sets everything except Quality, Gain Match and Delta, so loading one never changes the latency.

## Notes
- **Checked by `ulimtool --selftest`**:
  - the ceiling against a 32x reference true-peak meter, at every mode, quality and rate (44.1 to 192 kHz);
  - bit-exact transparency and exact latency, Delta null, Gain Match accuracy;
  - aliasing and THD, no clicks on tones, knee ramps and automation of every control;
  - the upward lift's gating, and dither noise levels.
- **Mode feel is a design.** Times and clip amounts are calibrated by measurement, not against the original hardware or software. Expect to tweak them after a listening session. Research and design notes: `docs/PLAN.md`, `docs/research/`.
- **CPU** (`ulimtool --bench`, 48 kHz stereo, share of one core):

  | Case | CPU |
  |---|---|
  | Mastering, typical | about 1 % |
  | Mastering, worst case (Aggressive, heavy clipping, dither) | about 2 % |
  | Low Latency | about 1.2 % |
  | Mastering at 96 kHz, worst case | about 4 % |

## AI assistants (agent control)
Ultralimit can be read and adjusted by an AI assistant (for example Claude Code) through the free HeadIntoSound AI tools (`hisagent`, the "headintosound" MCP server). An assistant can see the plug-ins open in your DAW, read the parameters, the input and output levels (plus loudness in LUFS, true peak and gain reduction) and the preset, change parameters, load presets, and play an audio file through a hidden copy of the plug-in to try settings (nothing is played aloud and your recording is never changed). Parameters it sets are outside the plug-in's undo; it tells you what it changed and the values before.

The small **AI** badge in the top-right corner of the window shows what an assistant did a moment ago. Click it to switch **Agent control** off for this instance (the badge is crossed out); the switch is saved with your project. Nothing leaves your computer: the plug-in only answers programs of your own Windows user.
