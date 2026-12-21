# TODO — immediate tasks & bug fixes

Long-term milestones live in `ROADMAP.md`. This file is the near-term, checkable list.

## Blocked (needs environment / Robert)

- [x] **P0 — Shell/git verification:** done Cycle 14 (verified live). Shell restored via escalated execution; `git status` / branch / submodule inventory and link check all ran (see `HANDOFF.md` Cycle 14). Local `main` was 5 behind origin; synced by stash → fast-forward → pop with zero conflicts and nothing dropped.
- [ ] **P0 — Muse.ai council:** Edge CDP `:9222` verified live Cycle 14 (200 OK, 56 targets read back and searched). A `muse.ai` tab ("Muse", `https://muse.ai/`) is open but that is **not** `claude.ai` — zero `claude.ai` URLs exist, so the council cannot convene until a Claude.ai thread for this project exists in Edge. Robert: open the project's Claude.ai chat in Edge, then the debate runs. Consensus is advisory; Robert decides. The first code port (a major call) waits for this council or Robert's direct go.
- [x] **P1 — Upstream drift re-check:** Cycle 10 fetched upstream README + `docs/DESIGN.md` fresh (200 OK) and found real drift — upstream is v0.5.0 with P1+P2 shipped. All four phase contracts refreshed to v0.5.0. Cycle 11 re-verified no drift at v0.5.0. Cycle 12 check was **blocked** by the headless permission gate. Cycle 13 re-verified no drift at v0.5.0 (both fetches 200 OK, `phase1_tracker/` spot-checked). Cycle 14 re-verified no drift at v0.5.0 (both fetches 200 OK). Re-check each cycle.
- [ ] **P0 — Sub-agent sandbox:** workflow children failed with the same `windows_elevated setup_required` fault as the shell (verified Cycle 13, 5/5 children). Shell is restored in Cycle 14, but sub-agent execution was not retested this cycle — solo passes until a child run proves otherwise.
- [x] **Tier-2 first step:** `phase1_tracker/` port contract written from upstream docs (Cycle 2). Code port path is open (shell restored Cycle 14); start waits for council / Robert's go.
- [x] **Tier-2 contracts:** `phase2_brand/`, `phase3_music/`, `phase4_event/` port contracts written from upstream docs (Cycle 3); brand/OSC-MIDI items marked proposed + Robert-gated where upstream is silent.
- [ ] **P1 — Original repo link:** add Bob's canonical BOB'S GAME repository URL to `README.md` / `EXISTING-WORK.md` only when Bob confirms it. Never guess.
- [ ] **P1 — Canonical prompt hash:** `BUILDER-PROMPT.md` provenance claims `prompts.txt` is 13,170 bytes, SHA-256 `eadb1ac0…`; the file on `main` measures 13,270 bytes, SHA-256 `72d66f0d…` (verified Cycle 14). Canonical text is Robert's ruling — do not rewrite autonomously. Robert: confirm which edition is canonical, then the header is corrected.
- [ ] **P2 — Stale ruling text:** the BASE PROMPT SLOT inside `BUILDER-PROMPT.md` still carries the superseded Dec 18 morning "Always-Show" wording; the FINAL 22:41 One-UI ruling sits in the appended v3 section of the same file. Robert-owned canonical text; flag only, never edit silently.

## Done with shell restored (Cycle 14)

- [x] Fetch/pull origin, sync upstream forks (incl. forked submodules), resolve conflicts without dropping features. (Fast-forward `e24c889..09281cf`; no submodules exist.)
- [x] Inventory local/AI feature branches: only `main` exists locally and on origin; no `robertpelloni` feature branches, nothing stranded, no stash left behind.
- [x] `git submodule update --init --recursive`; verify a clean, buildable tree. (No submodules; docs tree verified by dead-link check, 0 dead.)
- [x] Sensitive-info sweep of all files (locations only in report — never copy values; vault + rotate). (Clean Cycle 14: zero credential-assignment matches.)

## Docs & hygiene

- [x] Create the core doc spine (VERSION/VISION/ROADMAP/TODO/DEPLOY/IDEAS/CHANGELOG/HANDOFF/MEMORY) — Cycle 1.
- [ ] Mirror every future feature/UI change in user manuals and help docs.
- [ ] Keep the single version string in `VERSION.md`; no hardcoded versions in app logic.

## QA backlog (starts when a surface exists)

- [ ] Route manifest + full Edge CDP crawl (Runtime/Log/Network/Page listeners on before navigating).
- [ ] Parallel Muse.ai internal-browser sweep; cross-verify discrepancies (localhost leaks, CORS, SameSite, env).
- [ ] Every control exercised with valid + malformed inputs; every write read back; `[QA-AUDIT-TEST]` payloads cleaned up after.
