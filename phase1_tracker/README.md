# Phase 1 — Tracker (port contract)

Webcam input, pose estimation, and a smoothed live skeleton overlay for DANCE.

**Upstream:** [UnitedBeatsLLC/dance](https://github.com/UnitedBeatsLLC/dance) — source of truth. This folder is scaffolding; implementation has not been copied here yet. This page is the port contract, grounded in the upstream README and `docs/DESIGN.md` v0.5.0 (fetched 2026-12-20, Cycle 10; supersedes the v0.1.0 grounding from Cycle 2).

## Upstream facts (verified from upstream docs)

- Run: `node game/server.js` → http://localhost:4176; 1–4 players.
- Six moves (`game/moves.js`), one per bar, 8-move phrases; best-pose-in-window scoring (PERFECT/GREAT/GOOD/MISS), independent per-dancer `PlayerTracker`, no fail state.
- Three input doors, one scoring core, all shipped upstream: (1) Camera + MediaPipe Pose (v0.3.0 + v0.2.x) — `game/posefeed.js` converts landmarks to poses, `game/zones.js` `ZoneAssigner` splits one frame into 4 stable slots with velocity-predicted matching; hooks are `window.__dancePersons(persons)` (multi-pose) and `window.__dancePose(playerIndex, pose)` (single slot); (2) Mirror mode Q/W/E/R/T/Y (always available, zero scoring drift); (3) Phone-as-controller (v0.4.0) — `game/controller.js` room, `/api/controller/join|pose|leave`, TV polls `/api/tv/state` every 400 ms.
- Camera frames are processed on-device; no video leaves the TV by design.
- Upstream P1 (done): MediaPipe Pose wiring + dancer-zone splitting. P2 (done): phone controllers + set builder (v0.5.0). P3 (done 2026-12-22): living-room display polish — big-screen typography 44px/20px, Next 4-move preview + dim canvas silhouettes via `renderPreview`. The Cycle 2 "P1 pending / phone roadmap" framing is stale and is removed.

## Port contract (what lands here, when the port runs)

1. **Input:** webcam frame → MediaPipe Pose landmarks, on-device only. No frames, images, or video are stored or transmitted.
2. **Bridge:** landmarks are normalized per dancer zone and handed to the upstream scoring core through `window.__dancePersons(persons)` (multi-pose) or `window.__dancePose(playerIndex, pose)` (single slot) — the exact same core mirror mode uses, so camera scoring cannot drift from the tested core. Port `game/posefeed.js` and `game/zones.js` (`ZoneAssigner`, velocity-predicted slot matching) as upstream ships them; do not reimplement zone logic.
3. **Overlay:** a smoothed live skeleton drawn per zone, readable at TV distance; smoothing must not add perceptible lag to scoring (score from landmarks, draw from the smoothed copy).
4. **Zones:** split one camera frame into up to 4 dancer zones (upstream P1, shipped). A dancer leaving a zone reads as MISS for that bar only — never a fail state, never shared lives. Crossing dancers must keep their slots (upstream velocity-predicted matching).
5. **Fallback:** mirror mode (Q/W/E/R/T/Y) stays available at all times, including mid-set, with identical scoring.

## Acceptance tests (port is done only when these pass)

- Same scripted pose sequence scores identically via camera hook and mirror mode (drift = 0 beyond landmark noise).
- 1, 2, and 4-zone splits each attribute poses to the correct `PlayerTracker`.
- Overlay renders at TV distance with no dropped scoring windows during a full 8-move phrase.
- No network egress of frames/landmarks during a session (verified in the Network log).

## Status

- Contract: written (Cycle 2), refreshed to upstream v0.5.0 (Cycle 10). Code port: **not started** — shell/git restored in Cycle 14 (verified), so the clone-and-run path is open; the port itself is a major call that waits for the multi-model council / Robert's go (see `../HANDOFF.md`). Upstream reports 17/17 tests at v0.5.0 (reported from upstream docs, not re-run here).
