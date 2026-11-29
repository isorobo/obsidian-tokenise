---
title: Wiki refresh 2026-11-29
type: report
date: 2026-11-29
tags: [metadata, wiki-refresh]
auto_generated: true
---

# Wiki refresh 2026-11-29

## Scan

| Measure | Count |
|---|---|
| Notes scanned | 531 |
| Fresh (before apply) | 24 |
| Modified | 0 |
| Unchanged | 507 |
| Quarantined | 0 |
| Orphans | 0 |
| Unique topics in use | 16 |
| Unique subjects in use | 31 |

The 3 fresh notes left after apply are the `never_write` files (`10_Sources/SOURCE-REGISTER.md`, `README.md`, `_CLAUDE.md`), as expected.

## Newly tagged

21 notes confirmed by `tk-plan` (all monitor topics on-vocabulary): 4 Academia, 5 Central-Banks, 9 Industry-Press, 1 International-Agencies, 2 Law-Regulation, and the 30_Areas note `Synthesis — Stablecoin Sources 2026` (stamped only, topics already present).

Topic frequency in the plan: stablecoins 12, blockchain-settlement 9, cbdc 5, market-infrastructure 4, tokenised-deposits 2, tokenisation 2, law/digital-assets 2, law 1, carbon-credits 1, law/property-rights 1.

New subject tags: `subject/hkma` (1), `subject/mas` (2), `subject/unidroit` (1).

Apply: 21 applied, 0 unchanged, 0 failed. Dry run touched frontmatter only, nothing under `50_MOCs/`, `_wiki/` or `SOURCE-REGISTER.md`.

## Re-stamp only

None.

## Pending Topic candidates

None. Off-vocabulary values: 0. Unknown enum values: 0.

## Schema issues

None raised this cycle. Standing items from earlier cycles (missing `ZA` jurisdiction, `30_Concepts` `domain: examples|sub-topic` leak) did not surface in this scan; they remain for the user.

## MOC candidates

Suggest mode only; nothing written to `50_MOCs/`. 21 notes considered, 0 already linked, 37 candidate placements, 0 unmapped. Written to `wiki-moc-candidates-2026-11-29.json`.

- **MOC - Stablecoins (12):** [[arXiv-2608-25600-Defending-Peg-Anomaly-Detection-DeFi-Stablecoins]], [[arXiv-2608-30225-Redefining-Stablecoins-Nominal-Real-Value-Maximum-Likelihood]], [[arXiv-2611-24659-ChainIT-Transaction-Truth-Stablecoin-Control-Plane]], [[arXiv-2611-30982-Algorithmic-Stablecoin-Predictive-PID-Controller]], [[Ledger-Insights-Brazil-B3-Open-BRL-Bank-Stablecoin]], [[Ledger-Insights-EBA-DeFi-Risks-Investors-MiCA-Stablecoins]], [[Ledger-Insights-Finteum-DLT-FX-Swaps-Circle-Investment]], [[Ledger-Insights-Korea-Draft-Digital-Asset-Legislation-Bank-Controlled-Stablecoin-Issuers]], [[Ledger-Insights-SBI-SMBC-Solana-Joint-Venture-Stablecoin-Tokenization]], [[OCC-FR-2026-04089-GENIUS-Act-Issuance-Proposed-Rule-Federal-Register]], [[Synthesis — Stablecoin Sources 2026]], [[Treasury-FR-2025-18226-GENIUS-Act-Implementation-ANPRM]]
- **MOC - Blockchain-Settlement (9):** [[arXiv-2608-25600-Defending-Peg-Anomaly-Detection-DeFi-Stablecoins]], [[arXiv-2611-24659-ChainIT-Transaction-Truth-Stablecoin-Control-Plane]], [[ECB-PR-2026-DLT-Assets-Eligible-Eurosystem-Collateral]], [[HKMA-Launch-CMU-Digital-Asset-Platform-2026]], [[Ledger-Insights-EBA-DeFi-Risks-Investors-MiCA-Stablecoins]], [[Ledger-Insights-Finteum-DLT-FX-Swaps-Circle-Investment]], [[Ledger-Insights-SBI-SMBC-Solana-Joint-Venture-Stablecoin-Tokenization]], [[Ledger-Insights-SNB-UBS-SIX-Swiss-Financial-Ledger-Helvetia]], [[MAS-Tokenised-MAS-Bills-SG-Test-Network-Wholesale-CBDC-2026]]
- **MOC - CBDC (5):** [[ECB-Interview-2026-Vujcic-Kurier-Digital-Euro]], [[HKMA-Launch-CMU-Digital-Asset-Platform-2026]], [[Ledger-Insights-ECB-Presidential-Pick-Digital-Euro-Holding-Limits]], [[Ledger-Insights-SNB-UBS-SIX-Swiss-Financial-Ledger-Helvetia]], [[MAS-Tokenised-MAS-Bills-SG-Test-Network-Wholesale-CBDC-2026]]
- **MOC - Finance (6):** [[ECB-PR-2026-DLT-Assets-Eligible-Eurosystem-Collateral]], [[HKMA-Launch-CMU-Digital-Asset-Platform-2026]], [[Ledger-Insights-BlackRock-HKD-Tokenized-MMF-Ant-StanChart]], [[Ledger-Insights-Brazil-B3-Open-BRL-Bank-Stablecoin]], [[Ledger-Insights-ECB-Presidential-Pick-Digital-Euro-Holding-Limits]], [[MAS-Guide-Tokenisation-Bank-Deposits-2026]]
- **MOC - Private-Law-Convergence (2):** [[OCC-FR-2026-04089-GENIUS-Act-Issuance-Proposed-Rule-Federal-Register]], [[Treasury-FR-2025-18226-GENIUS-Act-Implementation-ANPRM]]
- **MOC - Law (1):** [[Ledger-Insights-Korea-Draft-Digital-Asset-Legislation-Bank-Controlled-Stablecoin-Issuers]]
- **MOC - Property-Rights (1):** [[UNIDROIT-COP31-Antalya-VCC-Principles-2026]]
- **MOC - Carbon-Credits (1):** [[UNIDROIT-COP31-Antalya-VCC-Principles-2026]]

## Housekeeping observations

- Verify: `ok: true`, 0 unexpected paths, 0 held, 0 stubs left untagged.
- `_wiki/` did not exist before this run and does not exist now.

## Working tree

38 dirty paths in the vault (uncommitted). Suggested commit message: `chore(wiki): weekly refresh 2026-11-29, 21 notes tagged`.

## Pending your decision

- Commit the working tree (auto-commit is off; this run never commits).
- Standing: watchlist cadence and surface edits recommended by monitors; adding schema values such as `ZA`; SOURCE-REGISTER stays frozen or opts into a register-link step.
- Placing the 37 MOC candidates into the hand-curated MOCs.

## Next steps

Review the MOC candidates above and link them from the relevant MOCs in `50_MOCs/`, then commit.
