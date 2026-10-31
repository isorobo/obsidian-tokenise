---
title: Wiki refresh 2026-11-01
type: report
date: 2026-11-01
tags: [metadata, wiki-refresh]
auto_generated: true
---

# Wiki refresh 2026-11-01

## Scan

| Measure | Count |
|---|---|
| Notes scanned | 437 |
| Fresh (before) | 40 |
| Modified (before) | 2 |
| Unchanged (before) | 395 |
| Quarantined | 0 |
| Orphans | 0 |
| Tag targets | 39 |

## Newly tagged

38 notes tagged and stamped by `tk-plan` and `apply` (0 failed, 0 unchanged).

- 10_Sources: 33 notes (Academia 11, Central-Banks 7, Industry-Press 8, International-Agencies 3, Law-Regulation 4; exact paths in `apply-plan-2026-11-01.json`). Subjects added: `subject/bis` (1), `subject/unidroit` (2).
- 30_Concepts: 5 notes (CBDC, Eurodollar, Hierarchy-of-Money, Programmable-Money, Seigniorage-vs-Reserve-Carry).

## Re-stamp only

None.

## Held

| Note | Reason |
|---|---|
| `30_Concepts/Singleness-of-Money.md` | Mapper proposed 3 new topics on top of existing `topic/finance/stablecoins`, which breaks the cap of 3 after merge. Entry moved to the plan's `held` list. |

Proposed `note_overrides` entry for the user (pick up to 3 including the existing stablecoins topic), for example:
`"30_Concepts/Singleness-of-Money.md": [topic/finance/stablecoins, topic/finance/monetary-hierarchy, topic/finance/cbdc]`

## Pending Topic candidates

None. No off-vocabulary topics found, and `in_use_not_in_vocabulary` is empty.

## Schema issues

None raised by `tk-plan` this cycle (`unknown_enum_values` empty).

## MOC candidates (suggest mode, nothing written to `50_MOCs/`)

49 candidate links across 38 considered notes (11 already linked). Grouped by target MOC:

| MOC | Candidates |
|---|---|
| MOC - Stablecoins | 10 |
| MOC - Finance | 13 |
| MOC - Blockchain-Settlement | 9 |
| MOC - Law | 5 |
| MOC - Agentic-AI | 4 |
| MOC - CBDC | 4 |
| MOC - Carbon-Credits | 2 |
| MOC - Property-Rights | 2 |

Full link list: `wiki-moc-candidates-2026-11-01.json`. No unmapped notes.

## Housekeeping observations

- Verify: `ok: true`. Remaining fresh notes are the three `never_write` files (SOURCE-REGISTER, README, _CLAUDE); the remaining modified note is the held one.
- `_wiki/` does not exist, before or after the run.

## Working tree

49 uncommitted paths. Nothing was committed.

## Pending your decision

- Topic override or cap decision for `30_Concepts/Singleness-of-Money.md` (see Held).
- Apply the MOC candidate links by hand in `50_MOCs/`.
- Standing: watchlist cadence and surface edits recommended by monitors; adding schema values such as `ZA`; auto-commit on or off; SOURCE-REGISTER frozen or opt-in link step.

## Next steps

Suggested commit message: `chore(wiki): tag 38 notes and stamp metadata (2026-11-01 refresh)`.
