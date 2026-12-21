# Memory — BOB'S GAME 2.0 (project record)

Durable, non-sensitive facts for the next session. No secrets, no credential values — locations only, ever.

## Identity

- **This repo:** BOB'S GAME 2.0 — legacy, story & revival home for Bob's Game. Truth and lineage live here.
- **Playable sibling:** DANCE (`UnitedBeatsLLC/dance`) — Kinect-inspired psytrance TV multiplayer; start `node game/server.js`. Its repo is the source of truth for runnable code.
- **Lineage:** see `EXISTING-WORK.md` (United Beats LLC projects; Lum Kourlos / candlestixxx backend and web lineage). Bob's original-game repo URL is added only when Bob confirms it — never guessed.

## Decisions on record

- DANCE and Bob's Game grow **in parallel**, connected and credited, kept distinct. Never present DANCE as the original game; never imply a link means merged codebases.
- Phase folders (`phase1_tracker` … `phase4_event`, `sets/`) are planning scaffolds until code is deliberately ported, attributed, and tested.
- **Parity-first, one UI by default** (Robert, Dec 18 final ruling): match competitor layout/mental model; organize with tabs/sections/ordering; Simple/Advanced only per-surface by Robert's ruling; never delete/narrow a feature to pass a surface.
- Single version string lives in `VERSION.md`; never hardcode versions in app logic.
- Claims are labeled verified / reported / proposed / unknown; every write is read back before it's called done.

## Operating rules (from the master directive)

- Commit + push automatically only when automated checks pass; a failed check stops the leg and is reported.
- Deploys/external sends need automated checks + unanimous pass from 2+ models of different providers.
- Billing, credentials, irreversible actions, third-party rights/data → Robert. His word is the kill switch.
- Heavy jobs run below-normal priority; archive, don't delete; 10–15% resource margin.
- Kill only project-specific orphan PIDs; never kill-all-by-name, never own process, never user tabs.
