---
title: "Wiki refresh report 2026-11-22"
type: report
date: 2026-11-22
tags: [metadata, wiki-refresh]
auto_generated: true
---

# Wiki refresh report: 2026-11-22

Engine `wiki-tokenise`, headless run. Config keys `engine`, `reports_dir` and `moc_mode: suggest` were present. `_wiki/` did not exist before the run and does not exist now.

## Scan

| Measure | Count |
|---|---|
| Notes scanned | 511 |
| Fresh (no wiki_hash) | 25 |
| Modified (hash drift) | 0 |
| Unchanged | 486 |
| Orphans | 0 |
| Quarantined | 0 |
| Stubs | 0 |
| Cap violations | 0 |

The 25 fresh notes were 22 tag targets plus 3 `never_write` files (`10_Sources/SOURCE-REGISTER.md`, `README.md`, `_CLAUDE.md`), which stay fresh by design.

## Newly tagged

22 notes, all confirmed as-is from on-vocabulary monitor topics (`tk-plan` plan-check: 0 errors, 0 warnings). Dry run, then apply: 22 applied, 0 unchanged, 0 failed. Frontmatter only (`wiki_indexed`, `wiki_hash`, `wiki_role`, plus `subject` on 3); no file under `50_MOCs/`, `_wiki/` or `SOURCE-REGISTER.md` was touched.

Topic frequency in the plan: agentic-ai 8, stablecoins 8, blockchain-settlement 8, market-infrastructure 5, finance 4, tokenised-deposits 3, law/securities 2, cbdc 2, law/digital-assets 2, real-estate 1, property-rights 1.

Publisher subjects added to 3 notes: `subject/hkma` (1), `subject/mas` (2). The other 19 carry no subject because the issuer is press, academic or not in `org_subject` (for example ECB, NY Fed, FinCEN, Treasury).

## Re-stamp only

None.

## Pending Topic candidates

None. `in_use_not_in_vocabulary` is empty and the mapper reported no off-vocabulary values.

## Schema issues

- The scan reports a vocabulary count of 16 from `90_Templates/template - source.md`, while the orchestrator brief describes a closed set of 14. No note uses a value outside the list in the brief, but the template's set has grown by two. Worth confirming which is canonical.
- No unknown enum values were reported by the mapper this week.
- Standing issue: no `ZA` jurisdiction value in the schema (not re-tested this run).
- `org_subject` has no entries for ECB, NY Fed, FinCEN or Treasury, so those notes carry no publisher subject. Not an error; a config decision.

## MOC candidates

Suggest mode only; nothing written to `50_MOCs/`. 22 notes considered, 0 already linked, 44 candidate links (a note can appear under several MOCs). Full list: `99_Meta/wiki-tokenise/wiki-moc-candidates-2026-11-22.json`. Unmapped: none.

| Target MOC | Candidates |
|---|---|
| MOC - Finance | 12 |
| MOC - Agentic-AI | 8 |
| MOC - Blockchain-Settlement | 8 |
| MOC - Stablecoins | 8 |
| MOC - CBDC | 2 |
| MOC - Law | 2 |
| MOC - Private-Law-Convergence | 2 |
| MOC - Property-Rights | 1 |
| MOC - Real-Estate | 1 |

Notable placements: the FinCEN CIP and Treasury GENIUS Act proposals are the two MOC - Private-Law-Convergence candidates (via `topic/law/digital-assets`); the Ocree/CSE/Apex pilot is the only MOC - Real-Estate candidate; the Project Guardian collateral note is the only MOC - Property-Rights candidate.

## Housekeeping observations

- `verify`: ok true, 0 unexpected, 0 held, 3 remaining fresh (the `never_write` files).
- No `_wiki/` resurrection.
- Boundary check: no change under `50_MOCs/`, `10_Sources/SOURCE-REGISTER.md`, `_wiki/` or `watchlist.md`.
- An earlier unrestricted `moc` call (508 notes considered, 288 candidates) wrote the candidates file first; it was re-run with `--plan` and the file now reflects the 22 notes tagged this week only.

## Working tree

39 dirty paths in the vault at verify time (the 22 newly stamped notes, other monitor-written sources and state, plus pre-existing `.obsidian` changes). Nothing was committed. Suggested commit message: `chore(wiki): weekly refresh 2026-11-22, 22 notes tagged`.

## Pending your decision

- Confirm whether the closed topic set is 14 or 16 values (template currently yields 16).
- Add `ZA` to the jurisdiction enum if South African items are to be accepted.
- Watchlist cadence and surface edits recommended by monitors (none in this stage).
- Auto-commit on or off.
- SOURCE-REGISTER stays frozen, or an opt-in register-link step.
- Place the 44 MOC candidate links in the hand-curated MOCs.
- Optionally add `org_subject` entries for ECB, NY Fed, FinCEN and Treasury.

## Next steps

1. Review `wiki-moc-candidates-2026-11-22.json` and link the notes into the relevant MOCs.
2. Commit the vault changes.
