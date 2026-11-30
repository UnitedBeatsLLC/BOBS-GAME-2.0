# DANCE and BOB'S GAME 2.0 — parallel project link

BOB'S GAME 2.0 is the story and revival home for the Bob's Game legacy. DANCE is the related playable project, developed in parallel.

## Canonical DANCE source

- Repository: [UnitedBeatsLLC/dance](https://github.com/UnitedBeatsLLC/dance)
- Game entry point: [`game/`](https://github.com/UnitedBeatsLLC/dance/tree/main/game)
- Design: [`docs/DESIGN.md`](https://github.com/UnitedBeatsLLC/dance/blob/main/docs/DESIGN.md)
- Start command, as documented upstream: `node game/server.js`

This directory is an **integration pointer**, not a vendored copy or Git submodule. Keep the upstream repository as the source of truth. If the project later chooses to vendor DANCE, bring over the complete tested project and its history deliberately, and document synchronization and attribution rather than copying selected files ad hoc.

## Parallel growth agreement

1. Keep Bob's original game history and the revival narrative in this repository, with primary sources and corrections as they become available.
2. Keep DANCE's runnable implementation and technical decisions in `UnitedBeatsLLC/dance`.
3. Link between both repositories and clearly credit contributors.
4. Describe the root `phase*_.../` and `sets/` folders as planning scaffolds until implementation is actually integrated.
5. Do not present DANCE as the original Bob's Game or imply that a link means the codebases have been merged.
