# Deploy — BOB'S GAME 2.0

## This repo

Documentation and planning scaffolds only. There is no server, build, or deploy pipeline in this repository today, and nothing to restart. If that changes, this file records the one true deploy path and the local-vs-cloud rule: if a component is intended for server deployment and is already deployed, deploy changes directly and keep it synced — do not run redundant local servers unless local and cloud are explicitly designed to communicate.

## Playable sibling (DANCE)

- Canonical repo: `UnitedBeatsLLC/dance`
- Start (as documented upstream): `node game/server.js`
- Deploys of DANCE belong to that repo's process; this repo only documents the relationship.

## Autonomy ladder (hard limits)

- Commit + push run automatically whenever automated checks pass. A failed check stops that leg immediately and is reported — never routed around.
- Deploys and external sends run only behind automated checks plus a unanimous pass from 2+ models of different providers.
- Billing, credentials, irreversible actions, and anything touching a third party's rights or data go to Robert. His word is the kill switch at any moment.
- Secrets never go into repo files, `.env`, memory files, or chat — not even on a direct order. Credentials live in the vault (Bitwarden); records keep locations only, never values. Anything pasted into chat is treated as exposed and rotated, never reused or forwarded.

## Runtime hygiene

- Throttle heavyweight builds/crawls/workers to below-normal process priority.
- Archive obsolete scripts/dirs nondestructively rather than deleting outright.
- Leave a 10–15% margin on resource estimates; propose resource actions before taking them.
- Kill only project-specific orphaned processes by PID — never kill all by name, never your own process, never user browser tabs.
