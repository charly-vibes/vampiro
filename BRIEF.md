# Project status brief

## Purpose / current state

none

## Focus

none

## In flight

- vampiro-0bt — Adopt kaya: research record as the single source of truth (status: open; priority: 1; age: 6d)
- vampiro-0bt.1 — Bootstrap kaya record: inventory, seed, capture recipe, kaya check green locally (status: open; priority: 1; age: 6d)
- vampiro-0bt.5 — kaya record gates: hooks, CI parity, record-lag (status: open; priority: 1; age: 6d; blocked by: vampiro-0bt.1)
- vampiro-0bt.6 — kaya publication: generated dossier in docs + link check (status: open; priority: 1; age: 6d; blocked by: vampiro-0bt.5)
- vampiro-0bt.7 — kaya SSOT cutover: versions.ddl.toml pin + duplicate-doc retirement (status: open; priority: 1; age: 6d; blocked by: vampiro-0bt.6)
- vampiro-5vr — docs: apply README front-door standard v0.4 (§5.1) (status: open; priority: 1; age: 15d)
- vampiro-9mf — Implement property tests (no Hegel) (status: open; priority: 1; age: 15d; blocked by: vampiro-z0a)
- vampiro-uiu — P1: Upgrade value proposition to falsifiable VP in README, AGENTS.md, openspec (status: in_progress; priority: 1; age: 4d)
- vampiro-z0a — Research: Hegel property-based testing plan (antithesis-research) (status: open; priority: 1; age: 15d)
- vampiro-3h9 — Declare [tests] for 82 stub contract TOMLs (ah check no-tests-declared) (status: open; priority: 2; age: 29d)
- vampiro-mzw — Pretender skew recurrence: local 0.10→0.13 false-fails ddl-pretender-gate vs 0.10.0 baseline (status: open; priority: 2; age: 4d)
- vampiro-052 — Migrate to syn 3.x (Dependabot PR #16 closed — source-breaking) (status: open; priority: 3; age: 29d)

## Blocked / waiting

- vampiro-0bt.5 — kaya record gates: hooks, CI parity, record-lag (status: open; priority: 1; age: 6d; blocked by: vampiro-0bt.1)
- vampiro-0bt.6 — kaya publication: generated dossier in docs + link check (status: open; priority: 1; age: 6d; blocked by: vampiro-0bt.5)
- vampiro-0bt.7 — kaya SSOT cutover: versions.ddl.toml pin + duplicate-doc retirement (status: open; priority: 1; age: 6d; blocked by: vampiro-0bt.6)
- vampiro-9mf — Implement property tests (no Hegel) (status: open; priority: 1; age: 15d; blocked by: vampiro-z0a)

## Next / ready

- vampiro-0bt — Adopt kaya: research record as the single source of truth (status: open; priority: 1; age: 6d)
- vampiro-0bt.1 — Bootstrap kaya record: inventory, seed, capture recipe, kaya check green locally (status: open; priority: 1; age: 6d)
- vampiro-5vr — docs: apply README front-door standard v0.4 (§5.1) (status: open; priority: 1; age: 15d)
- vampiro-z0a — Research: Hegel property-based testing plan (antithesis-research) (status: open; priority: 1; age: 15d)
- vampiro-3h9 — Declare [tests] for 82 stub contract TOMLs (ah check no-tests-declared) (status: open; priority: 2; age: 29d)
(2 more omitted)

## Parked

none

### Needs re-triage

none

## Recent

- 931e957270012ee6f035f577c1f51544c0803ec1 feat(release): attach wild contract bundle to releases (bd wild-u54) (2026-11-27T22:30:56Z)
- 02755fa94529ea620f176a06d6f5e526c5a4a0c1 chore(gate): adopt pre-existing findings into pretender ledger (fleet pretender 0.13.0 metric fix) (2026-11-27T18:55:48Z)
- 5f4c43d9c2119074b50240edd5d50bcac4a3523c Merge pull request #61 from charly-vibes/beads/export-vampiro-mzw (2026-11-27T15:07:41Z)
- d7be1f59666aa45c65d8ddf0fa36d60033b55acf beads: vampiro-mzw — retype task→bug, gate under 0vb.9, clean title (2026-11-27T15:03:54Z)
- 00e09e6b45ffeccc18bbab41125046cc49e88fb1 beads: export — file vampiro-mzw (pretender skew recurrence 0.10→0.13) (2026-11-27T15:00:01Z)
(195 more omitted)

## Health + confidence

Health: **amber** — basis: signals — owner: none — reason: orphan_commits: 19 commits in the 14-day window link no tracker id or open work-item path: 02755fa94529ea620f176a06d6f5e526c5a4a0c1 (chore(gate): adopt pre-existing findings into pretender ledger (fleet pretender 0.13.0 metric fix)); 164db7746babd3c833b31361ce1563bea54caaa6 (chore(openspec): adopt the 2.1 artifact layout); 1c58864024406ca2c8b62af84409fd2f9f76465e (chore(deps): bump genesis-vibes from 0.13.2 to 0.13.4 (#57)); 599e9fa8112a1b12892250aaa638ebbd2f61a2e2 (docs: wire release page into book SUMMARY + link ecosystem landing (DDL-1db)); 63e11ea94c75d70167ff5b80fcc5b3f73793c872 (gates: adopt the declared-backlog ratchet for ah check); 7402bf125c58d4ec375c673b48153736237ddca1 (Merge pull request #55 from charly-vibes/docs/fleet-standard-s6-s7); 7edab3ce92ac6e24b3f3bb39626a2a686434b53f (docs: regenerate SUMMARY and roadmap pages with the new context source); 931e957270012ee6f035f577c1f51544c0803ec1 (feat(release): attach wild contract bundle to releases (bd wild-u54)); ae4f0df53718a000c2c0169630d2ed57da5cadc4 (docs: build the project-context page from config.yaml); b1f93091d41816e9de3494b44b0cabd58efffa0f (beads: close the gate tickets); b8cf3df7bf4538e4c336bc8afe546c2541cf029d (chore: dogfood podras — managed block, curation scaffold, committed brief); c11b06b5c16df58052900bbca8f3283f5623b3fb (Merge pull request #60 from charly-vibes/chore/release-0.6.2-changelog); cf6be93d59f0b54a52cf8dd8f66aaeb354a38259 (Merge pull request #59 from charly-vibes/fix/ci-planning-gate); d9f7d6796ed8990196e6a496c2edab496117b5d4 (chore(gates): render the managed gate blocks from .ddl/config.toml); dbc331a7807482568fcc58ad5c8d385822555e19 (chore(openspec): migrate project.md into config.yaml; pin 2.1.0); e8430714da94950cdb4bc154464b61f7e12ef0a4 (beads: gate the filed tickets under the approval issue); fa5649013953f23dc19cdce0290942a3ea4d8a92 (chore(deps): bump clap_complete from 4.6.11 to 4.6.12 (#58)); fe3d325d61d43cd6b8e624aaab5ae5b9a0f54732 (docs(changelog): 0.6.2 maintenance entry + backfill 0.6.1); ff31c2301ac22231bd2fad16c9c13a52baeb48b4 (chore(deps): bump clap from 4.6.7 to 4.6.9 (#56))
- signal: orphan commits — 19 commits in the 14-day window link no tracker id or open work-item path: 02755fa94529ea620f176a06d6f5e526c5a4a0c1 (chore(gate): adopt pre-existing findings into pretender ledger (fleet pretender 0.13.0 metric fix)); 164db7746babd3c833b31361ce1563bea54caaa6 (chore(openspec): adopt the 2.1 artifact layout); 1c58864024406ca2c8b62af84409fd2f9f76465e (chore(deps): bump genesis-vibes from 0.13.2 to 0.13.4 (#57)); 599e9fa8112a1b12892250aaa638ebbd2f61a2e2 (docs: wire release page into book SUMMARY + link ecosystem landing (DDL-1db)); 63e11ea94c75d70167ff5b80fcc5b3f73793c872 (gates: adopt the declared-backlog ratchet for ah check); 7402bf125c58d4ec375c673b48153736237ddca1 (Merge pull request #55 from charly-vibes/docs/fleet-standard-s6-s7); 7edab3ce92ac6e24b3f3bb39626a2a686434b53f (docs: regenerate SUMMARY and roadmap pages with the new context source); 931e957270012ee6f035f577c1f51544c0803ec1 (feat(release): attach wild contract bundle to releases (bd wild-u54)); ae4f0df53718a000c2c0169630d2ed57da5cadc4 (docs: build the project-context page from config.yaml); b1f93091d41816e9de3494b44b0cabd58efffa0f (beads: close the gate tickets); b8cf3df7bf4538e4c336bc8afe546c2541cf029d (chore: dogfood podras — managed block, curation scaffold, committed brief); c11b06b5c16df58052900bbca8f3283f5623b3fb (Merge pull request #60 from charly-vibes/chore/release-0.6.2-changelog); cf6be93d59f0b54a52cf8dd8f66aaeb354a38259 (Merge pull request #59 from charly-vibes/fix/ci-planning-gate); d9f7d6796ed8990196e6a496c2edab496117b5d4 (chore(gates): render the managed gate blocks from .ddl/config.toml); dbc331a7807482568fcc58ad5c8d385822555e19 (chore(openspec): migrate project.md into config.yaml; pin 2.1.0); e8430714da94950cdb4bc154464b61f7e12ef0a4 (beads: gate the filed tickets under the approval issue); fa5649013953f23dc19cdce0290942a3ea4d8a92 (chore(deps): bump clap_complete from 4.6.11 to 4.6.12 (#58)); fe3d325d61d43cd6b8e624aaab5ae5b9a0f54732 (docs(changelog): 0.6.2 maintenance entry + backfill 0.6.1); ff31c2301ac22231bd2fad16c9c13a52baeb48b4 (chore(deps): bump clap from 4.6.7 to 4.6.9 (#56))

## Sources & freshness

| source | status | observed_at | staleness | detail |
| --- | --- | --- | --- | --- |
| beads | present | 2026-11-27T15:03:52Z | fresh | none |
| git | present | 2026-11-27T22:30:56Z | fresh | none |
| openspec | present | 2026-11-02T22:41:04Z | stale | none |
| whisper | present | 2026-11-27T15:10:41Z | fresh | none |
| curation | present | 2026-11-18T21:12:08Z | fresh | none |

Curation: updated_at 2026-11-18T21:12:08Z; confirmed_at none.

Freshness: generated_at 2026-12-01T22:03:15Z; per-source observed_at and staleness are listed above.
