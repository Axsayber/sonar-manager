# Sonar Manager

[![Source code on GitHub](https://img.shields.io/badge/source-GitHub-181717?logo=github&logoColor=white)](https://github.com/Axsayber/sonar-manager)
[![Report an issue](https://img.shields.io/badge/issues-welcome-d73a4a?logo=github&logoColor=white)](https://github.com/Axsayber/sonar-manager/issues)

A [Windhawk](https://windhawk.net) mod that watches running processes and
switches the **game channel** preset in SteelSeries Sonar to match the game
you are playing. When no mapped game is running, it can restore a default
preset (or leave Sonar alone).

![Sonar Manager — how it works](sonar-manager-how-it-works.png)

## Highlights

- **Zero-config auto-matching** — games are recognized by exe name and
  version info, no setup needed.
- **Per-game presets** with a Games list, process triggers and spatial audio
  overrides.
- **Spatial audio, volume boost & smart volume** written into the Sonar
  presets you switch to.
- **Microphone processing** — noise gate, ClearCast AI and compressor.
- **Discord echo fix** for screen sharing, fully reversible.
- **Safe by design** — everything it writes is snapshotted and restored on
  disable; your manual edits in Sonar always win.

## How it works

- Runs as a Windhawk *tool mod* in its own `windhawk.exe` process — nothing is
  injected into games or Sonar.
- Finds the local Sonar API automatically (the port SteelSeries Sonar listens
  on, validated with `GET /configs`). All traffic stays on your PC
  (`127.0.0.1`) — the mod never connects to the internet.
- At the configured check interval it scans running processes against your
  Games list and applies the mapped preset via `PUT /configs/{id}/select`.

## Installation

1. Install [Windhawk](https://windhawk.net).
2. In Windhawk, open **Mods** → search for **Sonar Manager** (once published)
   or install `sonar-manager.wh.cpp` manually via the mod's *Install from
   source* option.

## Settings overview

- **Default preset** — applied to the game channel when no mapped game is
  running; leave empty to never touch Sonar outside games.
- **Automatic game matching** (on by default) — recognizes games without any
  configuration via exe names, version info and a built-in alias table.
- **Games list** — per-game rows: preset name, optional process trigger
  (takes priority over auto-matching), per-game spatial audio override.
- **Spatial audio for all presets** — mode (Headphone/Speaker), immersion and
  distance sliders; per-game rows can override on/off.
- **Volume boost & smart volume** — written into every preset the mod applies,
  gated by the *Write audio settings into presets* toggle (off by default).
- **Microphone processing** — noise gate (manual or auto threshold), ClearCast
  AI with intensity, compressor level; applied to the selected mic preset.
- **Check interval (seconds)** — master lever for all periodic activity (2–300).
- **Fix Discord screen share echo** — off by default; mutes Discord's playback
  sessions only on the Sonar Microphone device while a screen share is live.

## Restoring when disabled

- Before writing audio fields into a preset, the mod stores that preset's
  original values (and its own copy of what it wrote) in Windhawk settings.
- On disable/uninstall each field is reverted **only if you haven't changed it
  in Sonar afterwards** — your manual edits always win.
- The previously selected preset is re-selected on disable, but only while
  Sonar still sits on the one the mod last switched to.

## Notes

- SteelSeries Sonar must be running; the mod retries discovery automatically.
- Manual changes in Sonar are respected: a hand-switched preset is left alone
  until the mod's own target game changes.

## Links

- **Windhawk mod page:** pending publication via
  [ramensoftware/windhawk-mods#8896](https://github.com/ramensoftware/windhawk-mods/pull/8896)
- **Issue tracker:** <https://github.com/Axsayber/sonar-manager/issues>