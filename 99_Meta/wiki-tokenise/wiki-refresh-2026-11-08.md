---
title: Wiki refresh report 2026-11-08
type: report
date: 2026-11-08
tags: [metadata, wiki-refresh]
auto_generated: true
---

# Wiki refresh report: 2026-11-08

## Scan

| Measure | Count |
|---|---|
| Notes scanned | 461 |
| Fresh (no wiki_hash) | 27 |
| Modified (hash drift) | 1 |
| Unchanged | 433 |
| Orphans | 0 |
| Quarantined | 0 |
| Unique topics in use | 16 |
| Unique subjects in use | 31 |

Config keys confirmed before any write: `engine: wiki-tokenise`, `reports_dir: 99_Meta/wiki-tokenise`, `moc_mode: suggest`. `_wiki/` did not exist before the run and does not exist now.

## Newly tagged

25 notes tagged and stamped by `tk-plan` then `apply` (dry run first, frontmatter only, 0 failed, nothing under `50_MOCs/`, `_wiki/` or `SOURCE-REGISTER.md`).

- 10_Sources/Academia: 6 notes (arXiv 2507-14808, 2605-15934, 2606-07442, 2609-02208, 2609-05663, 2611-01799).
- 10_Sources/Central-Banks: 8 notes (ECB Cipollone speech; HKMA FinTech Week and Project Ensemble; MAS Future of Finance Institute; four NY Fed items).
- 10_Sources/Industry-Press: 5 Ledger Insights notes.
- 10_Sources/Law-Regulation: 4 notes (FinCEN/OFAC, OCC bulletin, OCC FR, Treasury FR).
- 30_Areas: the Synthesis note on stablecoin sources 2026 (stamped; topic already present).
- 30_Concepts: `Singleness-of-Money` (topics added: `topic/finance/monetary-hierarchy`, `topic/finance/cbdc`).

Subjects added: `subject/hkma` (2 notes), `subject/mas` (1 note).

Topic frequency in the plan: stablecoins 14, blockchain-settlement 10, market-infrastructure 9, agentic-ai 5, law 4, tokenisation 3, cbdc 3, tokenised-deposits 2, finance 2, law/securities 1, monetary-hierarchy 1.

## Re-stamp only

None. The one modified note was already counted among the 25 tag targets.

## Pending Topic candidates

None. The off-vocabulary sweep found no values outside the vocabulary (`in_use_not_in_vocabulary` empty, `off_vocabulary` empty). Nothing is held.

Note for the user: the vocabulary loaded from `90_Templates/template - source.md` has 16 topics, two more than the 14 listed in the orchestrator brief (`topic/finance/monetary-hierarchy` and `topic/finance/seigniorage-reserves` are present). The template and the brief disagree; the template was treated as authoritative.

## Schema issues

None reported by `tk-plan` (`unknown_enum_values` empty, 0 cap violations, 0 rule warnings). The known open items (no `ZA` jurisdiction value; `30_Concepts` `domain: examples|sub-topic` leak) did not surface this cycle.

## MOC candidates

Suggest mode only. No MOC file was written. 25 notes considered, 1 already linked, 47 candidate placements (one note can appear under several MOCs). Full list in `wiki-moc-candidates-2026-11-08.json`.

| MOC | Candidates |
|---|---|
| MOC - Stablecoins | 13 |
| MOC - Finance | 12 |
| MOC - Blockchain-Settlement | 10 |
| MOC - Agentic-AI | 5 |
| MOC - Law | 5 |
| MOC - CBDC | 2 |

Unmapped: none. Examples of placements: the three agentic arXiv papers (2609-02208, 2609-05663, 2611-01799) belong under MOC - Agentic-AI and MOC - Blockchain-Settlement; the four US regulatory items (FinCEN/OFAC, OCC x2, Treasury) belong under MOC - Law and MOC - Stablecoins; the ECB Cipollone speech and arXiv 2605-15934 belong under MOC - CBDC.

## Housekeeping observations

- Verify: `ok: true`, 0 unexpected paths. The 3 notes still fresh are the `never_write` files (`10_Sources/SOURCE-REGISTER.md`, `README.md`, `_CLAUDE.md`), as expected.
- No stubs, no quarantined files, no stale MOCs.

## Working tree

41 dirty paths in the working tree (includes this run's 25 tagged notes and the new report and plan files, plus the earlier uncommitted source notes). Nothing was committed. Suggested commit message: `chore(wiki): weekly metadata refresh 2026-11-08, 25 notes tagged`.

## Pending your decision

- Add the MOC candidate links above to the hand-curated MOCs in `50_MOCs/` (this stage never writes them).
- Reconcile the vocabulary count (template has 16 topics, orchestrator brief lists 14).
- Standing choices: watchlist cadence and surface edits recommended by monitors; adding schema values such as `ZA`; auto-commit on or off; whether SOURCE-REGISTER stays frozen or gets an opt-in register-link step.

## Next steps

1. Review and commit the working tree.
2. Place the MOC candidates by hand.
