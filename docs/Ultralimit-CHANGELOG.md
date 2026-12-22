# Changelog

## 1.1.0 (2026-12-22)

### Added
- **Agent control.** AI assistants (Claude Code and other MCP clients, through `hisagent`) can read and set this plug-in while it is open in your DAW: status with input and output levels, parameters, presets, and a look at the editor. They can also run an audio file through it offline (`process`).
- An **AI** badge in the editor. Click it to switch agent access off for this instance; the choice is saved with the project. Agents' recent messages appear next to it.

### Changed
- The -16 LUFS target is now labelled "Streaming, podcast".
- Agents also see loudness (short-term, integrated, range, true peak) and gain reduction in status.
- Nothing else about the sound changed; saved projects and presets load as before.
