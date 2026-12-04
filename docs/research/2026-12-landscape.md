# Research: open-fire-platform landscape and state (2026-12-03)

Read-only research done on 2026-12-03. GitHub facts come from read-only `gh` calls that day, and web sources were read the same day.

**Status:** these are **recommendations, not decisions.** The maintainer hasn't chosen a direction yet. The maintainer's triage rule for side projects:
- A similar OSS project exists → contribute or give the code away.
- A commercial product exists → archive.
- Something better exists → use it.

## Headline

**A free, open-source records system with NERIS reporting now exists: Resgrid.**
- Resgrid Core (Apache-2.0, C#/.NET) merged a records system in Sep 2026 ([#495](https://github.com/Resgrid/Core/pull/495)–[#497](https://github.com/Resgrid/Core/pull/497)).
- It includes NERIS validation, submission and correct-and-resubmit.
- A NERIS/NFIRS toggle followed in Oct 2026 (#540, release 4.877.0) ([docs](https://docs.resgrid.com/web-app/records/incident-reports/)).

That is most of what open-fire set out to be. **Recommended outcome: contribute small pieces upstream, then archive.**

## State as of 2026-12-03, verified from the code

- **What exists:**
  - A NestJS API of about 10.1k lines of TS, with 13 spec files.
  - An append-only Postgres event store (`apps/api/src/core/pg-event-store.ts`).
  - NERIS schema code generation; 42 generated HTML screens; SSE; a command board and a simulator.
- **Simulated or missing:**
  - NERIS submission is simulated without credentials (`apps/api/src/neris/neris.gateway.ts`) and has never been run against the NERIS test environment.
  - The user store is in memory and seeded. PII vaults are in memory. Production login is open.
  - There is no EMS (NEMSIS) module.
- **CI's `build-test` job has never passed.** `.github/workflows/ci.yml` runs `npm install` on a pnpm workspace and fails with `EUNSUPPORTEDPROTOCOL workspace:*`. The `docker-build` job passes. `CONTRIBUTING.md` also still says `npm install`.
- **The upstream schema repo is gone.** `github.com/ulfsri/neris-framework`, the codegen source, returned **404** on 2026-12-03.
  - FSRI's technical reference now lists XLSX schemas on S3 plus an OpenAPI spec (release 1.5.3, 2026-11-16).
  - Regenerating the types would need an OpenAPI-based generator.
- **Adoption:** 0 stars, 0 forks, 0 issues, one maintainer.

## Landscape

| Name | Type | License | Last activity | Stack | Coverage |
|---|---|---|---|---|---|
| [Resgrid Core](https://github.com/Resgrid/Core) | OSS + hosted SaaS | Apache-2.0 | 2026-11-30 | C#/.NET | **High.** CAD, personnel, shifts, AVL, plus records with NERIS submit and resubmit. Has immutable revisions and fail-closed protected content. No ePCR. Free hosted tier capped at 10 entities ([pricing](https://resgrid.com/pricing)). |
| [OpenNERIS](https://github.com/jamesmyers4/open-neris) | OSS | MIT | 2026-08-31 | Next.js/TS/Prisma/PG | **Medium.** NERIS incident entry, validation gate, review queue, submit client. Never run against real NERIS. 0 stars. |
| [neris-nodejs-client](https://github.com/ulfsri/neris-nodejs-client) | OSS (FSRI) | MIT | pushed 2026-12-01 | TS | Client only. [#27](https://github.com/ulfsri/neris-nodejs-client/issues/27) "code does not build any more", open since 2025-12-13. Not published to npm. |
| [NerisSharp](https://github.com/Levrum/NerisSharp) | OSS | MIT | 2026-10-01 | C# | Client and models only. |
| NERIS data-capture app | free, federal | – | live | web | Reporting only, no records system ([FAQ](https://www.usfa.fema.gov/nfirs/neris/faq/ux/)). |
| North Carolina (ImageTrend Elite), Pennsylvania no-cost option | free, state-provided | – | – | – | In-state departments only. |
| ESO, ImageTrend, Tyler, First Due | commercial | – | – | – | Full records system plus NERIS. ESO and ImageTrend hold the NERIS V1 badge. |
| [FireCARES](https://github.com/FireCARES/firecares) | OSS | MIT | 2022-12 | JS/Python | Risk analytics only; dormant. |

**Context:**
- NFIRS was retired in Feb 2026.
- In Jan 2026 Senators Klobuchar and Marshall asked the DOJ and FTC to look at consolidation in fire-department software ([release](https://www.klobuchar.senate.gov/public/index.cfm/2026/1/klobuchar-marshall-urge-doj-and-ftc-to-investigate-consolidation-of-firefighter-software)). No enforcement action was found.

**How open-fire's distinctive features compare with Resgrid:**
- **Event store:** Resgrid has immutable revisions and an audit history.
- **PII vault:** Resgrid's protected content fails closed.
- **Schema-pinned codegen:** Resgrid pins a NERIS contract version and validates both locally and against NERIS.

Only the TypeScript stack and the AGPL license remain unique to open-fire.

## Recommended contributions, smallest first

1. **Fix `ulfsri/neris-nodejs-client` #27 and publish the client to npm.**
   - The README lists "compile and publish to a registry" under future ideas, and OpenNERIS notes the client isn't installable.
   - The stack matches (TS), and the license is MIT.
   - The README says to "start from the issue tracker, especially if a proposed change is large." Expect slow review: every merge seen was by FSRI staff, and the sibling Python client has had outside PRs open since 2026-08.
2. **Prove a real NERIS submission, and publish the fixtures.**
   - No OSS project has done this yet.
   - FSRI's [vendor onboarding](https://neris.fsri.org/technical-reference) is open to anyone: get a vendor account and test department, create and update an incident, station and unit, then request a compatibility check.
   - This would help OpenNERIS and Resgrid users.
3. **OpenNERIS** (MIT, TS): its stated top gap is an admin screen for `nerisFdId`. Open an issue first; the project has never received a PR.

**Don't build a NERIS module for Resgrid; it already has one.** Its CONTRIBUTING says "ask first before embarking on any significant pull request", and the maintainer wrote 96 of the last 100 PRs.

FSRI doesn't want a reference records system. The client README says it "is not a place to put your product business logic."

## License tradeoff

- Pulling MIT or Apache code into AGPL open-fire is fine.
- Pushing open-fire code to MIT or Apache projects means relicensing those pieces permissively. The sole author can do that, but it gives up the AGPL's "nobody can close it and resell it" protection.

## If the project continues anyway

1. Switch CI to pnpm (`pnpm/action-setup` + `pnpm install --frozen-lockfile`), and update CONTRIBUTING.
2. Replace the dead `neris-framework` codegen source with FSRI's OpenAPI spec.
3. Get NERIS test-environment credentials and run real submissions.
4. Real OIDC login and a DB-backed user store.
5. A pilot department, which is outside the project's control.
