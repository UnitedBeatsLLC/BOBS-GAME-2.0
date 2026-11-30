# BOB'S GAME 2.0 — Legacy, Story & Revival

**This repository is the story and revival home for Bob's Game.** It preserves the legacy, records the people and history behind it, and documents how the work grows forward. DANCE is its living, playable sibling: it carries the dance-game thread forward while Bob's Game's own story remains visible and distinct.

## Two threads, growing together

- **BOB'S GAME — legacy and revival:** the original work, its history, the people behind it, and the ongoing account of its revival belong here. The original source and history should be linked by their owner rather than guessed or rewritten.
- **DANCE — playable game:** the active DANCE implementation is maintained in [`UnitedBeatsLLC/dance`](https://github.com/UnitedBeatsLLC/dance). It is a Kinect-inspired, streamlined psytrance TV multiplayer game. That repository is the source of truth for its runnable code; this repository links to it rather than keeping an incomplete or silently diverging copy.

These are parallel parts of one larger effort—not a claim that DANCE is the original Bob's Game, nor a replacement for its legacy. Each can develop on its own while this repository tells the connected story honestly.

## Play DANCE

See the [DANCE repository](https://github.com/UnitedBeatsLLC/dance) for current code, design, tests, and setup. To run its game, follow its README; the current quick start is `node game/server.js`.

## DANCE work areas

The phase folders below are planning/integration scaffolds, not copies of the upstream implementation. Keep them clearly identified as such until code is deliberately ported and tested.

- [`phase1_tracker/`](phase1_tracker/README.md) — webcam and live pose tracking
- [`phase2_brand/`](phase2_brand/README.md) — trails, particles, and Love Bug visuals
- [`phase3_music/`](phase3_music/README.md) — OSC/MIDI movement-to-music work
- [`phase4_event/`](phase4_event/README.md) — event and booth mode
- [`sets/`](sets/README.md) — Evolution Sets tracklists and notes
- [`dance/`](dance/README.md) — relationship to the playable DANCE project

## The legacy line

> Bob's Game is the legacy. BOB'S GAME 2.0 is its story and revival. DANCE grows alongside it as a playable United Beats project—connected, credited, and kept distinct.

## Repository guide

- [`REVIVAL.md`](REVIVAL.md) — the story and principles of the revival
- [`EXISTING-WORK.md`](EXISTING-WORK.md) — related projects and lineage
- [`DANCE-IMPORT.md`](DANCE-IMPORT.md) — DANCE integration map and upstream source-of-truth note
