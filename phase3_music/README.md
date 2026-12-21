# Phase 3 — Music (port contract)

Mapping movement and dance energy to music controls through OSC/MIDI for DANCE.

**Upstream:** [UnitedBeatsLLC/dance](https://github.com/UnitedBeatsLLC/dance) — source of truth. This folder is scaffolding; implementation has not been copied here yet. This page is the port contract, grounded in the upstream README and `docs/DESIGN.md` v0.5.0 (fetched 2026-12-20, Cycle 10; supersedes the v0.1.0 grounding from Cycle 3).

## Upstream facts (verified from upstream docs)

- Upstream is psytrance-sets-only by design: one continuous set, one move per bar, 8-move phrases. No per-song selection, no store.
- Upstream DESIGN v0.5.0 names **no** OSC or MIDI output. Movement-to-music control is **unknown** upstream — this phase extends DANCE, it does not port an existing upstream feature.
- Roadmap P2 (upstream, done at v0.5.0) is the set builder: 5 psytrance presets (Warm-Up 128/30, Classic 142/60, Peak 145/45, Marathon 140/90, Chill 122/20) plus custom BPM/minutes with Classic fallback (`presetById` in `game/moves.js`). P4 (Robert-confirm) is song/set licensing for commercial venues. P4 gates this phase: live music control touches licensing, which goes to Robert.
- Binding constraint: no fail state, no menus mid-set, each dancer scored independently. Music control must never pause, fail, or re-menu the set.

## Port contract (proposed — needs Robert/upstream go before code)

1. **Signal out, never control back:** aggregate dance energy (per-dancer best-pose judgements, combo state, phrase position) is mapped to OSC/MIDI messages. The music layer cannot alter scoring, timing, or the set's bar structure.
2. **Set stays whole:** mapping follows the upstream set model (continuous psytrance set, phrase-of-8 structure). No per-song switching is introduced here.
3. **Fail silent, party loud:** if the OSC/MIDI target is absent or drops mid-set, the game continues exactly as before — no error modal, no paused set. The failure is logged, not surfaced as a blocker.
4. **Licensing gate:** any use beyond private play (commercial venues, recorded sets) waits for Robert's ruling under upstream P4. Nothing here ships around that gate.

## Acceptance tests (done only when these pass)

- Scripted phrase produces the expected OSC/MIDI message sequence (read back from the receiving end, not just logged as sent).
- Disconnecting the music target mid-set changes zero scores and never interrupts the set.
- Mirror mode and camera hook produce identical music messages for the same canonical poses.
- No network egress of camera frames/landmarks; only the deliberate OSC/MIDI control stream leaves the machine.

## Status

- Contract: written (Cycle 3), explicitly **proposed** where upstream is silent. Code port: **not started** — no upstream OSC/MIDI spec exists to port, and licensing is Robert-gated (see `../HANDOFF.md`).
