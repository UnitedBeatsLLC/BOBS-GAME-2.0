# DANCE integration scaffold

This repository now has the DANCE work areas requested in the original go-now package. The canonical DANCE game and source remain in [UnitedBeatsLLC/dance](https://github.com/UnitedBeatsLLC/dance); this commit creates documentation scaffolding here and does **not** copy or vendor that repository's implementation.

## Layout

- [`phase1_tracker/`](phase1_tracker/README.md) — webcam input and live body/skeleton tracking.
- [`phase2_brand/`](phase2_brand/README.md) — trails, particles, and Love Bug visuals.
- [`phase3_music/`](phase3_music/README.md) — movement-to-music integration over OSC/MIDI.
- [`phase4_event/`](phase4_event/README.md) — event and booth mode.
- [`sets/`](sets/README.md) — Evolution Sets tracklists and notes.

The upstream repository currently has its playable game under `game/`, design material under `docs/`, and supporting tools under `tools/`. Treat that repository as the source of truth until code is intentionally ported into these phase folders.
