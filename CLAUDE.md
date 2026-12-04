# CLAUDE.md

**open-fire-platform**: free, AGPLv3 records and NERIS-reporting software for US fire departments. NestJS/TypeScript API, append-only Postgres event store, pnpm workspace.

## Read first

- **`docs/research/2026-12-landscape.md`**: the 2026-12-03 landscape research and verified state. **Read it before planning any work.**
  - Key finding: Resgrid (Apache-2.0) shipped an open-source records system with NERIS reporting in Sep 2026.
  - The recommendation is to contribute small pieces upstream (FSRI's `neris-nodejs-client`, OpenNERIS) and then archive.
  - **That is a recommendation, not a decision.** Ask the maintainer which direction they've chosen before doing feature work.
- Known breakages, also in that doc:
  - CI runs npm on a pnpm workspace, so `build-test` has never passed.
  - The codegen source `ulfsri/neris-framework` returns 404.
  - NERIS submission is simulated.

## Repo notes

- This repo is **public**. Never commit secrets; `.env.example` documents the keys.
- Docs live in `docs/`; see `docs/TASKS.md` for the original task plan.
