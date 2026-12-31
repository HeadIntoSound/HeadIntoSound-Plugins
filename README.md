# HeadIntoSound Plug-ins

Free audio plug-ins for Windows: a whole guitar rig shaped by AI assistants, guitar and bass amps, pedals, a vocal chain (compressor, de-esser, resonance suppressor), a mastering limiter and two editing tools.
Each one is a VST3 plug-in plus a standalone app. This repository holds the releases and the user guides; the source is not public.

**Download:** [Releases](../../releases). Each plug-in has its own release; pick the newest of each.

## The plug-ins

| Plug-in | What it is | Version |
|---|---|---|
| **Chime 30** | Class-A 30 W guitar amplifier: Normal and Top Boost channels, tremolo, reverb, cabinets, IR loader | 1.3.0 |
| **Crystal 120** | Clean stereo guitar amplifier with chorus and vibrato, two channels, distortion, reverb | 1.2.0 |
| **Ferv 65** | Dual-channel vibrato reverb guitar amplifier with three profiles ('65, '73, '78) | 1.2.0 |
| **Lowdown** | Bass amplifier: tube head, flip-top and drive voices, Clean Lows, DI blend, cabinets | 1.1.0 |
| **Monkeystorm** | Op-amp distortion pedal | 1.1.0 |
| **Chorus One** | BBD chorus / vibrato ensemble pedal | 1.1.0 |
| **Eras Delay** | Stereo delay pedal: 12 delay machines and a looper | 1.1.0 |
| **Heavenverb** | Stereo reverb pedal: 12 reverb machines | 1.1.0 |
| **Ultralimit** | Mastering limiter: 5 modes, true peak, loudness meters, dither | 1.1.0 |
| **Spectral Mender** | Spectral repair: captures a track and removes clicks, mouth noises, hum and anything you box in the spectrogram; finds guitar pops | 1.3.0 |
| **intocomp** | Studio compressor with four models: Glow (tube optical leveler), Snap (FET limiter), Velvet (tube vocal), Halo (modern optical) | 1.0.0 |
| **Sibil** | Vocal de-esser: turns down sharp S, SH, T and CH sounds | 1.0.0 |
| **Quell** | Dynamic resonance suppressor: turns down harsh, ringing frequencies only while they stick out; six sensitivity bands, mid/side, presets for every kind of track | 1.1.0 |
| **Last Tone** | A whole guitar rig an AI assistant shapes from words: "sound like 90s grunge", "warmer", "tighter low end". Guitar setting, 19 pedals, 9 amps, cabinets with mics and room, 18 effects, 107 styles, match to a reference recording or a song from your DAW, compare four sounds, learn your guitar, your own impulse responses | 1.1.0 |
| **Notewright** | Pitch and timing editor for single-voice recordings (vocals, bass, lead lines), note by note. *Preview* | 0.7.0 |
| **AI tools** | Lets AI assistants (Claude Code and other MCP clients) work on the plug-ins | 1.4.0 |

User guides: [docs](docs/). Each release zip also contains its guide.

## Install a plug-in

1. Download the plug-in's zip from [Releases](../../releases) and unzip it.
2. Close your DAW and double-click **`Install.cmd`** (one administrator prompt). It copies the VST3 to
   `C:\Program Files\Common Files\VST3`.
3. Open the DAW and rescan plug-ins (in Ableton Live: Settings > Plug-Ins > Rescan). The plug-ins appear under **HeadIntoSound**.

No administrator rights? Run `Install.cmd -PerUser` from a terminal: it installs to `%LOCALAPPDATA%\Programs\Common\VST3`;
add that folder as a VST3 folder in your DAW. The `.exe` in the zip is the standalone app and runs without installing.

Saved projects keep working across updates: install the new version over the old one.

## AI tools

The plug-ins can be read and controlled by AI assistants while they are open in your DAW: an assistant sees each
plug-in's settings, levels and presets, changes them, and can run audio files through a plug-in offline. Spectral Mender
and Notewright go furthest: an assistant can find and repair noises, or correct notes, with the same undo history you use.

1. Download **HeadIntoSound-AI-Tools** from [Releases](../../releases), unzip it, double-click **`Install.cmd`**
   (no administrator rights needed).
2. It installs two MCP servers, `headintosound` (`hisagent.exe`: every plug-in) and `notewright` (`nwagent.exe`), and
   adds them to Claude Code if it is installed. For other MCP clients it prints the configuration to paste.
3. Restart the assistant and ask it, for example, "what plug-ins are open?".

Everything stays on your computer: the plug-ins talk to the tools over a local named pipe, open only to your Windows
user. Every plug-in can be closed to assistants on its track (the **AI** badge in its window, or **Agent control** in
Spectral Mender's and Notewright's menus); the choice is saved with the project.
Details: [docs/AGENT_GUIDE.md](docs/AGENT_GUIDE.md) and [docs/NOTEWRIGHT_AGENT_GUIDE.md](docs/NOTEWRIGHT_AGENT_GUIDE.md).

## Requirements

- Windows 10 or 11, 64-bit
- A DAW that hosts VST3 plug-ins (made and tested with Ableton Live 12)
- Spectral Mender and Notewright capture from the DAW's Arrangement; they are made for Ableton Live.

The plug-ins and tools are not code-signed, so Windows SmartScreen may warn on first run: **More info > Run anyway**.

## Licence

Free to use, including commercially, for the music you make with them. See [LICENSE.md](LICENSE.md).
Product names are HeadIntoSound's; any other product names mentioned belong to their owners and are used only to
describe a sound, with no affiliation.

Bugs and questions: [Issues](../../issues).
