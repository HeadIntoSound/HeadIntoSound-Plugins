# Changelog

## 1.3.0 (2026-12-22)

### Fixed
- **Cleaner top end when the power amp is driven hard.** Bright playing through a clipping power amp made faint tones that don't belong to the notes (aliasing). They are now about 25 dB lower. The amp's own sound is unchanged. The plug-in needs more CPU for this.
- **Your own impulse responses now play at the level of the built-in cabinets.** They used to come out about 18 dB quieter. Projects saved before this version keep their old level, so your mixes don't jump; load the IR again to get the new level.

### Changed
- The latency is one sample longer at 48 kHz (reported to the DAW, so tracks stay aligned).

## 1.2.0 (2026-12-22)

### Added
- **Agent control.** AI assistants (Claude Code and other MCP clients, through `hisagent`) can read and set this plug-in while it is open in your DAW: status with input and output levels, parameters, presets, and a look at the editor. They can also run an audio file through it offline (`process`).
- An **AI** badge in the editor. Click it to switch agent access off for this instance; the choice is saved with the project. Agents' recent messages appear next to it.

### Changed
- One cabinet has a new name, "2x12 Ceramic" (same sound).
- The editor subtitle now reads "Class-A 30 W guitar amplifier".
- Nothing else about the sound changed; saved projects and presets load as before.
