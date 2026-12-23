# Ferv 65: user guide

Ferv 65 is a mono VST3 amp plug-in modelled on a **4×6L6 1960s American 2x12 combo**. It has three profiles, and the faceplate changes to match:

| Profile | Models | Character |
|---|---|---|
| **'65 Classic** | The mid-1960s circuit (also the 1967–68 version) | 85 W, the reference sound: glassy, scooped, lots of headroom. Pushed hard, it sags the most and clips round |
| **'73 Master Volume** | 1972–76 100 W master-volume model | Less preamp headroom, looser and bassier when pushed, with the most even harmonics. **Master** and **Pull Boost** work |
| **'78 135 W** | 1977–82 135 W ultralinear | The loudest and stiffest: very late breakup, little sag, harder clipping. Master and Pull Boost work |

![editor ('65)](img/ferv65/ferv65_65.png)
![editor ('73)](img/ferv65/ferv65_73.png)

## Install / load in Ableton Live 12
- Installed to `C:\Program Files\Common Files\VST3\Ferv 65.vst3` (`tools/install.ps1 -Plugin "Ferv 65"`, or the release zip's `Install.cmd`).
- In Live, open **Options > Preferences > Plug-Ins** and click **Rescan**. It appears under **Plug-Ins > VST3 > HeadIntoSound > Ferv 65**.
- Put it on a mono or stereo audio track with your audio interface's guitar input and Monitor **In**. The output is mono, sent to both sides.
- Turn **off** your interface's **Direct Monitor**. Otherwise you hear your dry guitar together with the amp arriving a few ms later, and it sounds like a dry DI with the amp "behind" it.
- Latency: 4 samples, plus about 1.5 ms (72 samples at 48 kHz) while the **Limiter** is on. Live compensates automatically.
- Standalone app: Start menu > **Ferv 65**.

## Input level
- Same convention as the other plug-ins: 0 dBFS = 0.5 V at the guitar jack.
- Set the interface gain so hard strums peak around **−12 to −6 dBFS** on the **IN** meter. Use the **INPUT** knob for anything else.
- This is a clean amp. With a single-coil guitar, the Vibrato channel starts to break up around Volume 5–6 ('73: about 4.5) and the Normal channel around 8. The first breakup is in the power amp. These numbers come from the circuit model and still need checking against a real amp.

## Controls
| Control | What it does |
|---|---|
| **Input 1 / 2** (faceplate) | Click a jack to plug in: it picks the channel and the input. Input 2 is 6 dB quieter, for hot pickups. |
| **Channel** | Normal, Vibrato (reverb and tremolo live here), or **Both**: both channels jumpered, mixed. |
| **Bright** | 120 pF bright cap. Adds sparkle at low Volume settings and fades out toward Volume 10. Try it off with fuzz. |
| **Volume / Treble / Middle / Bass** | The American-style tone stack, modelled exactly together with the Volume and Bright. Middle at 0 with Treble and Bass up gives the classic deep scoop. |
| **Reverb** | Long two-spring tank: about 3 s decay, with the treble arriving later (the "drip"). It sits before the last preamp stage, as in the amp, so lots of reverb with a high Volume gets gritty. The '73 and '78 profiles drive the tank more gently. |
| **Speed / Intensity** | The photocell tremolo ("Vibrato" on the amp): 3–11 Hz, with a sharp dip and a slow recovery. It never mutes completely, and some pulse remains even at Intensity 0, as on the real amp. |
| **Footswitch: Reverb / Vibrato** | The amp's two-button pedal. Vibrato is off by default. |
| **Master** ('73 and '78) | Turning it down also cuts the amp's negative feedback, so a high Volume with a low Master is rawer and grittier, not just quieter. |
| **Pull Boost** ('73 and '78) | About +10 dB into the last preamp stage, dark and thick. |
| **Speaker** | **Auto** (Bite 12 on the '65, Vintage 12 on the '73 and '78), Bite 12, Vintage 12, Bright 12, Off (DI), or **User IR** (*Load IR...*). Vintage 12 is fitted to a real 1971 combo cab. Bite 12 and Bright 12 start from that same cab body and are voiced from published speaker curves (Bite 12: a bit more upper-mid bite; Bright 12: a heavy-duty speaker, brighter with tighter bass). |
| **Gate / Output** | Input noise gate (fully left = Off) and final level trim. |
| **Auto Level** | On by default. Keeps the loudness roughly steady as Volume and Master go up, so they work as drive controls. It only turns down, never up. It lands within about ±1 dB of the clean level depending on what you play (tight, loud riffs on a driven '65 up to 2.5 dB lower, because the amp sags); with **Both** it turns down 1–2 dB too much. Turn it off for the real amp's level changes. Presets don't change it. |
| **Limiter** | On by default. A look-ahead limiter after Output keeps peaks at or below −1 dBFS. It adds about 1.5 ms; turn it off for the lowest latency while tracking. Presets don't change it. |

Double-click any knob to reset it. Switching profiles fades out and back in, so it never clicks.

**Presets:**
- Default
- Glassy Clean
- Edge of Breakup
- Cranked Classic
- '73 Master Crunch
- Pull Boost Lead
- Surf Drip
- Tremolo Pulse
- Fuzz Platform (both channels, bright off, for fuzz pedals later)

## Notes
- No source confirms which version of this amp Alex Turner used on record. The '73 is the most common of the later versions, not a confirmed match for his.

## AI assistants (agent control)
Ferv 65 can be read and adjusted by an AI assistant (for example Claude Code) through the free HeadIntoSound AI tools (`hisagent`, the "headintosound" MCP server). An assistant can see the plug-ins open in your DAW, read the parameters, the input and output levels and the preset, change parameters, load presets, and play an audio file through a hidden copy of the plug-in to try settings (nothing is played aloud and your recording is never changed). Parameters it sets are outside the plug-in's undo; it tells you what it changed and the values before.

The small **AI** badge in the top-right corner of the window shows what an assistant did a moment ago. Click it to switch **Agent control** off for this instance (the badge is crossed out); the switch is saved with your project. Nothing leaves your computer: the plug-in only answers programs of your own Windows user.
