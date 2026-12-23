# Changelog

## 1.2.0 (2026-12-22)

### Changed
- **The amp feels more like a tube amp when you push it, and the three profiles differ more.** Clean playing stays practically the same; driven sounds in saved projects change.
  - **Even harmonics stay when it is driven.** The two halves of the power stage are no longer perfectly equal, as in a real amp. With the output stage driven hard, the 2nd harmonic used to nearly vanish on the '73 and '78; now it grows with the drive.
  - **Power supply sag you can feel.** Hard chords pull the supply down and it recovers in about 0.1 to 0.2 seconds. The preamp and phase inverter follow it. Before, the supply recovered in a few milliseconds.
  - **'65 Classic** sags most and clips roundest, **'73 Master Volume** has the most even harmonics, **'78 135 W** stays stiff and clips hard.
- Breakup starts a little earlier and more gradually, by up to one number on Volume.
- Auto Level was measured again for the new sound.
- Parameters and presets are the same.

## 1.1.0 (2026-12-22)

### Added
- **Agent control.** AI assistants (Claude Code and other MCP clients, through `hisagent`) can read and set this plug-in while it is open in your DAW: status with input and output levels, parameters, presets, and a look at the editor. They can also run an audio file through it offline (`process`).
- An **AI** badge in the editor. Click it to switch agent access off for this instance; the choice is saved with the project. Agents' recent messages appear next to it.

### Changed
- The profiles are now called '65 Classic, '73 Master Volume and '78 135 W, and the speakers Bite 12, Vintage 12 and Bright 12 (same sound).
- One preset has a new name, "Cranked Classic" (same settings).
- Nothing else about the sound changed; saved projects and presets load as before.
