# TODO — immediate tasks & bug fixes

Long-term milestones live in `ROADMAP.md`. This file is the near-term, checkable list.

## Blocked (needs environment / Robert)

- [x] **P0 — Shell/git verification:** restored Cycle 23 (verified live; escalated PowerShell works): `main...origin/main` 0/0, only `main`, no submodules; Cycles 20–22 docs backlog (0.3.17–0.3.19) lands as 0.3.20. Restored again Cycle 29 (escalated `git status`/`log`/`branch` exit 0; HEAD `90091a1`; only `main`); Cycles 24–28 backlog (0.3.21–0.3.25) lands as 0.3.26. Restored again Cycle 32 (escalated `git fetch` clean, 0/0, only `main`, no submodules, HEAD `6e6d72e`); Cycle 31 backlog (0.3.28) lands as 0.3.29. Restored again Cycle 41 (escalated `git fetch` clean, synced, only `main`, no submodules, HEAD `95af7dc`); Cycle 40 backlog (0.3.37) lands as 0.3.38. Verified again Cycle 42 (escalated `git fetch` clean, synced, only `main`, no submodules, HEAD `8207beb`). Verified again Cycle 43 (escalated `git fetch` clean, only `main`, no submodules, HEAD `0fa37ae`, working tree clean). Verified again Cycle 46 (escalated `git fetch` clean, synced, only `main`, no submodules, HEAD `73cab9a`; Cycles 44–45 backlog lands as 0.3.43). Verified again Cycle 47 (escalated `git fetch` clean, synced, only `main`, no submodules, HEAD `625287e`, working tree clean). Verified again Cycle 50 (escalated `git fetch` clean, synced, only `main`, no submodules, HEAD `1803ffa`, working tree clean). Verified again Cycle 51 (escalated `git fetch` clean, synced, only `main`, no submodules, HEAD `4e2c29d`, working tree clean). Verified again Cycle 53 (escalated `git fetch` clean, synced, only `main`, no submodules, HEAD `9d51274`; Cycle 52 backlog (0.3.49) lands as 0.3.50). (History: working Cycles 14, 19, 23, 29, 30, 32; down Cycles 1–13, 15–18, 20–22, 24–28, 31 for non-escalated calls.)
- [ ] **P0 — Muse.ai council:** Edge CDP `:9222` verified live Cycle 53 with a full-list read (26 targets, `claude=0 muse=1`, `muse.ai` "Chat — Bobbi" present, zero `claude.ai` URLs; Cycle 52 full-list read was 250-line payload, `muse.ai` present; Cycle 51 count was 30 targets, `claude=0 muse=1`) — **zero `claude.ai` URLs**; `muse.ai` ≠ `claude.ai`, so the council cannot convene until a Claude.ai thread for this project exists in Edge. (Cycles 44–45 council checks were **partial** — fetches truncated before the full target list; Cycle 33 was **blocked** by the headless permission gate; Cycles 30, 32, 34, 35, 36, and 37 restore the full-list verification.) Robert: open the project's Claude.ai chat in Edge, then the debate runs. Consensus is advisory; Robert decides. The first code port (a major call) waits for this council or Robert's direct go.
- [ ] **P1 — Upstream drift re-check:** Cycle 10 fetched upstream README + `docs/DESIGN.md` fresh (200 OK) and found real drift — upstream is v0.5.0 with P1+P2 shipped. All four phase contracts refreshed to v0.5.0. Cycles 11, 13, 14, 15, 17, 18, 19, 20, 21, 22, 24, 25, 26, 27, 28, 29, 30, 31, 32, 34, 35, 36, and 37 re-verified no drift at v0.5.0 (fetches 200 OK). Cycles 12, 16, and 33 checks were **blocked** by the headless permission gate; Cycle 44 fetch was **denied** (`network access denied`) (drift **unknown** that cycle). Cycle 45 re-verified **no drift** at v0.5.0 (fetch 200 OK, spot-checked `phase1_tracker/`). Cycle 46 re-verified **no drift** at v0.5.0 (fetch 200 OK). Cycle 47 re-verified **no drift** at v0.5.0 (fetch 200 OK). Cycle 49 re-verified **no drift** at v0.5.0 (fetch 200 OK). Cycle 50 fetch was denied (`network access denied`) — drift **unknown**. Cycle 51 re-verified **no drift** at v0.5.0 (fetch 200 OK). Cycle 52 re-verified **no drift** at v0.5.0 (README + DESIGN fetched 200 OK). Cycle 53 re-verified **no drift** at v0.5.0 (README + DESIGN fetched 200 OK). Re-check each cycle.
- [ ] **P0 — Sub-agent sandbox:** workflow children failed with the same `windows_elevated setup_required` fault as the shell (verified Cycle 13, 5/5 children). Not retested in Cycles 14–15 — solo passes until a child run proves otherwise.
- [x] **Tier-2 first step:** `phase1_tracker/` port contract written from upstream docs (Cycle 2). Code port waits for the shell plus council / Robert's go.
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
