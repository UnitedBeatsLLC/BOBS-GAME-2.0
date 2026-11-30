# DANCE integration scaffold

The canonical DANCE project is maintained at [UnitedBeatsLLC/dance](https://github.com/UnitedBeatsLLC/dance). This repository creates planning areas for a future integration; it does not duplicate or vendor the upstream code. See [`dance/README.md`](dance/README.md) for the relationship and source-of-truth policy.

## Work areas

- [`phase1_tracker/`](phase1_tracker/README.md) — webcam input and live body/skeleton tracking.
- [`phase2_brand/`](phase2_brand/README.md) — trails, particles, and Love Bug visuals.
- [`phase3_music/`](phase3_music/README.md) — movement-to-music integration over OSC/MIDI.
- [`phase4_event/`](phase4_event/README.md) — event and booth mode.
- [`sets/`](sets/README.md) — Evolution Sets tracklists and notes.

Use the upstream repository for current game code and tests. Port code only as a deliberate, attributed, tested change.
