# Chime 30: user guide

Chime 30 is a VST3 amp plug-in modelled on a **classic British class-A 30 W amp** with a Top Boost channel (modern master-volume layout).

![editor](img/chime30/editor.png)

## Install / load in Ableton Live 12
- Installed to `C:\Program Files\Common Files\VST3\Chime 30.vst3`.
- In Live, open **Options > Preferences > Plug-Ins**, make sure **Use VST3 Plug-In System Folders** is on, and click **Rescan**.
- It then appears under **Plug-Ins > VST3 > HeadIntoSound > Chime 30**.
- Put it on an audio track:
  - Set the track input to the audio interface input your guitar is on, with Monitor **In**.
  - Keep the buffer small (64–128 samples) for low latency. The plug-in adds 4 samples of latency, plus about 1.5 ms (72 samples at 48 kHz) while the **Limiter** is on.
- Standalone app: Start menu > **Chime 30**. Pick your audio interface's ASIO driver in its **Options > Audio/MIDI Settings**.

## Getting the input level right
- The model assumes 0 dBFS = 0.5 V at the guitar jack.
- Set the interface gain so your hardest strums peak around **−12 to −6 dBFS** on Chime 30's **IN** meter. The amp then responds like a single-coil guitar into the real amp.
- If it is too clean or too dirty at every setting, adjust the **INPUT** knob. Don't use the interface gain for this.
- **GUITAR IN** chooses Left, Right or both inputs. On most interfaces, input 1 is Left.

## Controls
| Control | What it does |
|---|---|
| **Normal Volume** | Normal channel: one 12AX7 stage into the phase inverter. Darker, fuller, cleaner. |
| **Volume** (Top Boost) | Top Boost channel gain. Like the real amp, most of the action is in the first third of the knob. Roughly: 1–2 clean, 3–5 edge of breakup to crunch, 7+ cranked. |
| **Treble / Bass** | Exact model of the amp's Top Boost tone stack. It interacts, and both at noon is already mid-scooped. |
| **Bright** | Bright cap across the Top Boost volume pot. Adds sparkle at low volume settings, less effect when turned up. |
| **Cut** | The amp's Tone Cut. Turning it **up** removes highs in the power amp. Tames fizz when cranked. |
| **Master** | Master volume after the phase inverter, as on the modern master-volume version of the amp. Lower it to drive the preamp/PI with less power-amp breakup. |
| **Channel** | Normal, Top Boost, or **Both**: "jumpered", with both volumes mixed. |
| **Treble Boost** | Vintage germanium-style treble booster in front of the amp (Brian May / Rory Gallagher). **Boost** sets its gain. |
| **Tremolo** | Vintage-style amplitude tremolo (Speed, Depth). |
| **Reverb** | Spring reverb (Tone, Level). |
| **Cabinet** | 2x12 Blue (alnico speakers, the amp's classic sound), 2x12 Ceramic, 2x12 Room (darker), Off (DI, for your own cab sim), or **User IR** (*Load IR...* picks a .wav; the path is saved with the Live set). An IR is matched to the level of the built-in cabinets. In projects saved before version 1.3 it keeps its old, quieter level until you load it again. |
| **Gate** | Noise gate on the input. Fully left = Off. |
| **Output** | Final level trim (−24…+12 dB). |
| **Limiter** | On by default. A transparent look-ahead limiter after the Output knob keeps peaks at or below −1 dBFS, so the output never clips. It adds about 1.5 ms of latency. Turn it off when you want the lowest latency (for example while tracking); the plug-in then reports the shorter latency to Live. Switching it causes a 10 ms dip. Presets don't change it. |

Double-click any knob to reset it. Presets (top bar): Default, Clean Chime, Edge of Breakup, Cranked Top Boost, Normal Channel Warm, Jumpered Channels, Treble Booster Lead, Surf Tremolo.

## What's modelled
- **Signal chain:** 12AX7 input stage → Top Boost gain stage + cathode follower → tone stack → mixer → long-tailed-pair phase inverter → 4×EL84 cathode-biased push-pull with no negative feedback → output transformer → speaker.
- **Tube behaviour:** 12AX7 curves (Koren model) with grid-current blocking, cathode bias drift and Miller roll-off.
- **Power amp:** EL84 bias shift, rectifier sag and the speaker-impedance interaction.
- **Component values:** taken from the circuit, e.g. the 470 pF / 500k Brilliant volume network and the 56 pF / 22 nF / 1M tone stack.
- **Oversampling:** the nonlinear core runs at 8x (at least 352 kHz; 4x and 2x at higher project rates), and the clipping stages have extra anti-aliasing. Aliasing only comes near audible levels with every knob at 10 and very bright input.

## Known limits / next steps
- The model has been tuned on synthetic guitar DIs only. Next step: real single-coil guitar DI takes (drop WAVs in the factory's `tests/audio/real/`), then retune the gain staging and the cab EQ.
- The built-in cabs are EQ voicings. For the most realistic speaker sound, load an IR of a 2x12 cab with alnico blue speakers.

## AI assistants (agent control)
Chime 30 can be read and adjusted by an AI assistant (for example Claude Code) through the free HeadIntoSound AI tools (`hisagent`, the "headintosound" MCP server). An assistant can see the plug-ins open in your DAW, read the parameters, the input and output levels and the preset, change parameters, load presets, and play an audio file through a hidden copy of the plug-in to try settings (nothing is played aloud and your recording is never changed). Parameters it sets are outside the plug-in's undo; it tells you what it changed and the values before.

The small **AI** badge in the top-right corner of the window shows what an assistant did a moment ago. Click it to switch **Agent control** off for this instance (the badge is crossed out); the switch is saved with your project. Nothing leaves your computer: the plug-in only answers programs of your own Windows user.
