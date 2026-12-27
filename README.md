# 🎧 Sonar Manager

Watches running processes and switches the **game channel** preset in
SteelSeries Sonar to match the game you are playing. When no mapped game is
running, it can restore a default preset (or leave Sonar alone).

![Sonar Manager — how it works](sonar-manager-how-it-works.png)

## ✨ Highlights

- 🎯 **Zero-config auto-matching** — games are recognized by exe name and
  version info, no setup needed.
- 🎮 **Per-game presets** with a Games list, process triggers and spatial audio
  overrides.
- 🔊 **Spatial audio, volume boost & smart volume** written into the Sonar
  presets you switch to.
- 🎤 **Microphone processing** — noise gate, ClearCast AI and compressor.
- 💬 **Discord echo fix** for screen sharing, fully reversible.
- 🛡️ **Safe by design** — everything it writes is snapshotted and restored on
  disable; your manual edits in Sonar always win.

## ⚙️ How it works

- Runs as a Windhawk *tool mod* in its own `windhawk.exe` process — nothing is
  injected into games or Sonar.
- Finds the local Sonar API automatically (the port SteelSeries Sonar listens
  on, validated with `GET /configs`). All traffic stays on your PC
  (`127.0.0.1`) — the mod never connects to the internet.
- At the configured check interval it scans running processes against your
  Games list and applies the mapped preset via `PUT /configs/{id}/select`.

## 🔧 Settings

- **Automatic game matching** (on by default) — recognizes running games
  without any configuration: the mod compares each process's executable name
  and its ProductName/FileDescription version info against your Sonar game
  presets. A built-in alias table maps popular games to their exe names, so
  even short names like `cs2.exe` are recognized automatically; longer names
  match on recognizable game words (e.g. "valorant", "minecraft") and on
  fuzzy name similarity with a minimum score. When two presets tie for the
  same running process, the first one in Sonar's list wins — use a Process
  trigger to pick a specific preset when that matters.
- **Games list (per-game setup)** — add one row per game with the **+** button:
  - The **Game** field takes the name of a Sonar game preset; matching ignores
    case. On Windhawk 2.0+ your current presets are also offered as a dropdown.
  - Leave **Process trigger** empty to let automatic matching recognize this
    game by name; when any rows are listed, only those games take part in
    auto-matching (whitelist).
  - Fill in **Process trigger** with an exe name (e.g. `cs2.exe`) to switch to
    exactly this preset whenever that process runs — it takes priority over
    automatic matching.
  - **Spatial audio** — per-game override: *On* turns Sonar's virtual surround
    on for this game's preset, *Off* turns it off. The global mode and slider
    settings below apply to every game.
- **Spatial audio for all presets** — when on, every preset the mod applies to
  the game channel also gets Sonar's spatial audio (virtual surround) turned
  on. Individual games in the Games list can override this with their own
  Spatial audio dropdown. All global spatial controls live together in the
  **Spatial audio** settings section:
- **Spatial mode** — Headphone or Speaker, written to Sonar exactly like the
  Headphone/Speaker choice in its Spatial audio section.
- **Immersion (dB)** and **Distance (%)** sliders mirror Sonar's own spatial
  tuning: Immersion writes `reverbGainDB` (-12 = Performance … 0 = Immersion),
  Distance writes the inverted channel gain (`virtualSurroundChannels.*.gain`,
  stored 12…0 for display 0…100). Both apply to all presets, including
  per-game overrides. Speaker angles are never modified — Sonar's own layout
  is kept as-is.
- **Volume boost & Smart volume** — a separate section with Sonar's Volume
  Boost Gain (0–12 dB, written to the preset's `generalGain`) and Smart
  Volume on/off + level (written into `smartVolume`). Applied when the mod
  switches to a preset; nothing is written when values already match. The
  **Write audio settings into presets** toggle (in *General*, off by default)
  turns these writes on or off entirely — with it off, only the preset switch
  happens and fields inside your Sonar presets are never modified. Values
  written this way live inside the Sonar preset itself; see *Restoring when
  disabled* for what happens to them when the mod is turned off.
- **Microphone processing** — a separate section that writes into the
  microphone preset currently selected in Sonar: Noise Gate (on/off, an
  "automatically compute the threshold" toggle and a manual threshold in dB,
  Sonar's own default is -60), ClearCast AI noise cancellation with an
  intensity slider and the Compressor with its level slider. Applied on every
  pass; nothing is written when values already match. Values written this way
  live inside the Sonar preset itself; see *Restoring when disabled* for what
  happens to them when the mod is turned off. Turn **Apply microphone settings**
  off to leave your microphone effects untouched.
- **Default preset** — applied to the game channel when no mapped game is
  running. Leave empty to never touch Sonar outside games.
- **Check interval (seconds)** — the master lever of every periodic activity:
  how often processes are scanned, Sonar is synced and microphone settings are
  applied, and how often Discord's echo fix refreshes its mutes (2–300).
- **Fix Discord screen share echo** — off by default. While on and while
  Discord is running, the mod mutes Discord's *playback* sessions only on the
  `SteelSeries Sonar - Microphone` output device; it only acts while your
  default output device is part of the SteelSeries stack. Viewers of a screen
  share then hear your voice once instead of twice. Your microphone input in
  Discord is never touched, so you stay audible in voice channels. Manual mutes
  are respected; turning the option off restores everything the mod muted —
  even after a restart. The muting is scoped strictly to the Sonar microphone
  device, so it stays opt-in and never affects other output devices.

## 🔄 Restoring when disabled

- Before writing audio fields into a preset, the mod stores that preset's
  original values (and its own copy of what it wrote) in Windhawk settings.
- When the mod is disabled or uninstalled, those snapshots are restored: each
  field is reverted **only if you haven't changed it in Sonar afterwards** —
  your manual edits always win and are kept as-is.
- The preset that was selected before the mod's first switch is re-selected on
  disable, but only while Sonar still sits on the preset the mod last switched
  to; a manual selection change in Sonar is left untouched.
- If Sonar isn't running when the mod stops, field snapshots stay in Windhawk
  settings and are restored on the next clean disable. Uninstalling removes
  them together with the mod's storage, so written fields then remain as they
  are; disabling (not uninstalling) keeps them for a later restore.
- The earlier preset selection is remembered only for the running session — it
  is not stored. If Sonar can't be reached when the mod stops, that
  re-selection is skipped and the memory of it is lost.

## 📝 Notes

- SteelSeries Sonar must be running; the mod retries discovery automatically.
- Manual changes in Sonar are respected: if you switch to another preset by
  hand, the mod leaves it alone until its own target game changes; and it
  writes audio fields into a preset only at the moment of switching (see
  *Write audio settings into presets*).

## 📦 Installation

1. Install [Windhawk](https://windhawk.net).
2. In Windhawk, open **Mods** → search for **Sonar Manager** (once published)
   or install `sonar-manager.wh.cpp` manually via the mod's *Install from
   source* option.

## 🔗 Links

- **Source code & issue tracker:** <https://github.com/Axsayber/sonar-manager>
