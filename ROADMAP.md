# Roadmap — BOB'S GAME 2.0

Priority tiers are dynamic: re-rank as facts or bottlenecks shift. Tier 3 is never starved — it keeps a deliberate baseline slice.

## Tier 1 — Core / high-urgency (majority of effort)

- Keep the legacy/revival narrative sourced and truthful; add primary sources and Bob-confirmed links as they arrive.
- Maintain the DANCE bridge honestly: `dance/` stays an integration pointer; phase folders stay labeled scaffolds until code is deliberately ported and tested.
- Portfolio hygiene: clean, buildable working tree; submodule/branch state named, never dropped silently.

## Tier 2 — Active supporting (steady progress)

- Phase integrations, in order, each ported from `UnitedBeatsLLC/dance` with attribution and tests:
  1. `phase1_tracker/` — webcam input, pose estimation, smoothed skeleton overlay.
  2. `phase2_brand/` — movement-reactive trails, particles, Love Bug hand-following visuals.
  3. `phase3_music/` — movement/dance-energy → music control over OSC/MIDI.
  4. `phase4_event/` — projector/TV presentation, event/booth mode.
- `sets/` — Evolution Sets tracklists and notes.
- Parity-first UI groundwork for any future surface in this repo (one UI, organized not hidden).

## Tier 3 — Long-horizon (baseline slice, never zero)

- Exploratory spikes: white-label/theming hooks, multi-variant layouts (compact / guided / command-driven).
- Compatibility checks against upstream DANCE changes.
- Architectural hooks so far-off ideas in `IDEAS.md` stay warm and ready.

## Milestones

| Milestone | Definition of done | Status |
|---|---|---|
| M1 — Docs spine | VERSION/VISION/ROADMAP/TODO/DEPLOY/IDEAS/CHANGELOG/HANDOFF/MEMORY present and matching repo reality | Done — verified Cycle 6 by full read-back (19 Markdown files) |
| M2 — Verified baseline | Git state, branch/submodule inventory, and build check recorded from live commands | Done — verified Cycle 14 by live git commands (synced to origin `09281cf`, only `main`, no submodules, 0 dead links) |
| M3 — First tested port | One phase area ported from upstream with tests and attribution | Contracts written for all four phases (Cycles 2–3), refreshed to upstream v0.5.0 in Cycle 10 (P1+P2 shipped) and Cycle 79 (P3 display polish shipped upstream 2026-12-22); code port not started — waits for council / Robert's go (major call, directive §2) |
| M4 — Dual-agent QA | Edge CDP (:9222) + Muse.ai sweep over every route/control, zero blocking defects | Not started — no UI surface in this repo yet |

## Scope gate

New or staging repos are reference-staging only (pinned submodule reference, README, builder prompt; no build cycles) until Robert lifts the hold for that repo. This repo is established and builds normally — but today it holds docs and scaffolds, not runnable code.
