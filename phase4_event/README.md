# Phase 4 — Event mode (port contract)

Projector/TV presentation and event or booth experiences for DANCE.

**Upstream:** [UnitedBeatsLLC/dance](https://github.com/UnitedBeatsLLC/dance) — source of truth. This folder is scaffolding; implementation has not been copied here yet. This page is the port contract, grounded in the upstream README and `docs/DESIGN.md` v0.5.0 (fetched 2026-12-20, Cycle 10; supersedes the v0.1.0 grounding from Cycle 3).

## Upstream facts (verified from upstream docs)

- Upstream roadmap P3 (done 2026-12-22) is living-room display polish: big-screen typography 44px/20px, Next 4-move preview + dim canvas silhouettes via `renderPreview`, implemented + live-verified upstream. That is the closest upstream item to event presentation — display polish, not a separate event/booth mode.
- Upstream streamlining binds this phase directly: players (1–4) and set length are chosen once up front, no menus mid-set, no fail state, no pausing the party for menus.
- Phone-as-controller is shipped upstream (v0.4.0, `game/controller.js`; join by name, join order = player slot) — directly relevant to booth operation. The Cycle 3 "roadmap, not yet a feature" framing is stale and is removed.
- Upstream P4 (Robert-confirm) gates commercial-venue song/set licensing; a public booth is exactly that surface, so it waits for Robert.

## Port contract (proposed — display items verified upstream, booth items proposed)

1. **Same single surface, bigger room:** event presentation is the upstream game surface with P3 display polish (now shipped upstream: big-screen typography, Next 4-move preview silhouettes) — one UI, organized for projector distance. No separate hidden "event mode" surface, no Simple/Advanced split (Robert's Dec 18 parity-first ruling).
2. **Operator-light by design:** setup is the upstream flow (players + set length, chosen once). A booth operator never touches a menu mid-set; recovery from a dropped controller or camera is the always-available mirror-mode fallback (Q/W/E/R/T/Y).
3. **Attract without lying:** any attract/idle loop shows the real game surface and real moves (the six canonical moves), never a mock that the live surface cannot match.
4. **Licensing gate:** public/commercial booth use waits for Robert under upstream P4. Private demo use follows the upstream README as-is.

## Acceptance tests (done only when these pass)

- A signed-out, first-time walk (new operator, no coaching) goes from launch to a running set using only what the surface shows — setup, start, and fallback included.
- Score/combo, target silhouette, and phrase preview stay legible at projector distance for 1, 2, and 4 players.
- Killing the camera mid-set falls back to mirror mode with zero scoring drift and no set interruption.
- No network egress of camera frames/landmarks during an event session (verified in the Network log).

## Status

- Contract: written (Cycle 3), P3 refreshed Cycle 79 (P3 now shipped upstream 2026-12-22). P3 display items are verified upstream shipped; booth/attract items are **proposed**. Code port: **not started** — shell/git restored in Cycle 14 (verified); the port waits for the multi-model council / Robert's go, and commercial use additionally waits for Robert (licensing) (see `../HANDOFF.md`).
