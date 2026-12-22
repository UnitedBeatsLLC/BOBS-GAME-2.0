# Phase 2 — Brand visuals (port contract)

Movement-reactive trails, particles, avatar styling, and Love Bug hand-following visuals for DANCE.

**Upstream:** [UnitedBeatsLLC/dance](https://github.com/UnitedBeatsLLC/dance) — source of truth. This folder is scaffolding; implementation has not been copied here yet. This page is the port contract, grounded in the upstream README and `docs/DESIGN.md` v0.5.0 (fetched 2026-12-20, Cycle 10; supersedes the v0.1.0 grounding from Cycle 3).

## Upstream facts (verified from upstream docs)

- Upstream DESIGN v0.5.0 specifies moves, scoring, and input paths only. It names **no** trails, particles, avatar styling, or Love Bug system — brand visuals are **unknown** upstream, not a documented feature to port.
- The only display item upstream does name is roadmap P3 (done 2026-12-22): living-room display polish (big-screen typography 44px/20px, Next 4-move preview + dim canvas silhouettes via `renderPreview`) — that belongs to `phase4_event/`, not here.
- Constraint that does bind this phase: scoring is best-pose-in-window per dancer (`PlayerTracker`, no fail state), and visuals must never feed back into or distort that core.

## Port contract (proposed — needs Robert/upstream go before code)

1. **Read-only consumer:** visuals subscribe to the same landmark/score events the tracker emits (`window.__dancePose` path). They never write scores, never add lag to the scoring window, and mirror mode (Q/W/E/R/T/Y) drives them identically to camera input.
2. **One surface:** trails/particles/Love Bug render on the single game surface, organized by section/ordering — no separate "brand mode," no Simple/Advanced split (Robert's Dec 18 parity-first ruling).
3. **Love Bug:** a hand-following visual that tracks a dancer's hand landmarks; on landmark loss it fades out — it never invents a position and never blocks a MISS/PERFECT judgement from showing.
4. **TV readability:** effects stay readable at TV distance and never obscure the target-move silhouette or the score/combo readout.

## Acceptance tests (done only when these pass)

- Same scripted pose sequence with visuals on vs. off scores identically (visual layer changes zero judgements).
- Mirror mode and camera hook produce the same visual response for the same canonical pose.
- Target silhouette and score readout stay legible with maximum trail/particle load during a full 8-move phrase.
- No network egress of frames/landmarks during a session (verified in the Network log).

## Status

- Contract: written (Cycle 3), explicitly **proposed** where upstream is silent. Code port: **not started** — upstream has no brand-visual spec to port from (see `../HANDOFF.md`). Next step is Robert's go on the Love Bug direction in `../IDEAS.md`, not code.
