---
title: "Wiki refresh report 2026-11-15"
type: report
date: 2026-11-15
tags: [metadata, wiki-refresh]
auto_generated: true
---

# Wiki refresh report: 2026-11-15

Engine `wiki-tokenise`, headless run. Config keys `engine`, `reports_dir` and `moc_mode: suggest` were present. `_wiki/` did not exist before the run and does not exist now.

## Scan

| Measure | Count |
|---|---|
| Notes scanned | 489 |
| Fresh (no wiki_hash) | 31 |
| Modified (hash drift) | 0 |
| Unchanged | 458 |
| Orphans | 0 |
| Quarantined | 0 |
| Stubs | 0 |
| Cap violations | 0 |

The 31 fresh notes were 28 tag targets plus 3 `never_write` files (`10_Sources/SOURCE-REGISTER.md`, `README.md`, `_CLAUDE.md`), which stay fresh by design.

## Newly tagged

28 notes, all confirmed as-is from on-vocabulary monitor topics (`tk-plan` plan-check: 0 errors, 0 warnings). Apply: 28 applied, 0 unchanged, 0 failed. Frontmatter only; no file under `50_MOCs/`, `_wiki/` or `SOURCE-REGISTER.md` was touched.

Topic frequency in the plan: stablecoins 12, market-infrastructure 9, tokenisation 6, blockchain-settlement 5, law/securities 5, law 4, finance 3, agentic-ai 2, cbdc 2, tokenised-deposits 2, property-rights 1.

Publisher subjects added to 8 notes: `subject/esma` (1), `subject/hkma` (1), `subject/fsb` (2), `subject/imf` (3), `subject/federal-reserve` (1). The other 20 carry no subject because the issuer is press or not in `org_subject`.

## Re-stamp only

None.

## Pending Topic candidates

None. `in_use_not_in_vocabulary` is empty and the mapper reported no off-vocabulary values.

## Schema issues

- The scan reports a vocabulary count of 16 from `90_Templates/template - source.md`, while the orchestrator brief describes a closed set of 14. No note uses a value outside the list in the brief, but the template's set has grown by two. Worth confirming which is canonical.
- No unknown enum values were reported by the mapper this week.
- Standing issue: no `ZA` jurisdiction value in the schema (not re-tested this run).

## MOC candidates

Suggest mode only; nothing written to `50_MOCs/`. 28 notes considered, 0 already linked, 44 candidate links (a note can appear under several MOCs). Full list: `99_Meta/wiki-tokenise/wiki-moc-candidates-2026-11-15.json`. Unmapped: none.

| Target MOC | Candidates |
|---|---|
| MOC - Stablecoins | 12 |
| MOC - Finance | 13 |
| MOC - Law | 9 |
| MOC - Blockchain-Settlement | 5 |
| MOC - CBDC | 2 |
| MOC - Agentic-AI | 2 |
| MOC - Property-Rights | 1 |

Notable placements: `FSB-Schindler` and `arXiv-2611-10414` are the two MOC - Agentic-AI candidates; `BCB-Resolution-520` is the only Property-Rights candidate.

## Housekeeping observations

- `verify`: ok true, 0 unexpected, 0 held, 3 remaining fresh (the `never_write` files).
- No `_wiki/` resurrection.

## Working tree

46 dirty paths in the vault (the 28 newly stamped notes, the monitor-written sources and state, plus pre-existing `.obsidian` changes). Nothing was committed. Suggested commit message: `chore(wiki): weekly refresh 2026-11-15, 28 notes tagged`.

## Pending your decision

- Confirm whether the closed topic set is 14 or 16 values (template currently yields 16).
- Add `ZA` to the jurisdiction enum if South African items are to be accepted.
- Watchlist cadence and surface edits recommended by monitors (none in this stage).
- Auto-commit on or off.
- SOURCE-REGISTER stays frozen, or an opt-in register-link step.
- Place the 44 MOC candidate links in the hand-curated MOCs.

## Next steps

1. Review `wiki-moc-candidates-2026-11-15.json` and link the notes into the relevant MOCs.
2. Commit the vault changes.
