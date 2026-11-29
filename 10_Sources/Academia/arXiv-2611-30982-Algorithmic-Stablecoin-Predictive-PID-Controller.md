---
type: source
title: Design an Algorithmic Stablecoin based on a Predictive PID Controller
authors:
- Yuqiao Zhao
- Wai-Ki Ching
- Chi-Wing Wong
organisation: arXiv
source_type: paper
venue: arXiv q-fin.CP
year: 2026
date_published: '2026-11-23'
url: https://arxiv.org/abs/2611.30982
doi: '10.48550/arXiv.2611.30982'
jurisdiction:
- INTL
domain:
- stablecoins
- monetary-policy
doctrine: []
instrument:
- stablecoin-algorithmic
register_section: ''
status: draft
created: 2026-11-29
tags:
- source
- algorithmic-stablecoin
- pid-controller
- peg-stability
- arxiv
watchlist_channel: arxiv-q-fin-rwa
topic:
- topic/finance/stablecoins
wiki_indexed: '2026-11-28T17:09:14Z'
wiki_hash: 502d79ea9e56beb119a68977102809a4eb75cef9aff3ffdeaa4621210ef6b0b3
wiki_role: wiki
---

# Design an Algorithmic Stablecoin based on a Predictive PID Controller

## Citation

Yuqiao Zhao, Wai-Ki Ching, Chi-Wing Wong. "Design an Algorithmic Stablecoin based on a Predictive PID Controller". arXiv q-fin.CP, 23 November 2026. https://arxiv.org/abs/2611.30982.

## One-line summary

A simulation-based design for an algorithmic stablecoin whose peg is steered only by a PID controller fed with ARIMA price forecasts, relevant as a contrast to reserve-backed designs.

## Key claims

- The paper proposes an algorithmic stablecoin controlled only by a predictive Proportional-Integral-Derivative (PID) controller.
- The controller uses price forecasts from an ARIMA model as part of its input.
- Simulations suggest that under ideal market conditions the stablecoin keeps its price within a predefined range over the long term.
- The design restores prices to the anchor interval after exogenous disturbances in the simulations.
- The evidence is simulation only and assumes ideal market conditions; the paper reports no live deployment (abstract page read; full text unread).

## Excerpts

> "We design an algorithmic stablecoin controlled only by a predictive Proportional-Integral-Derivative (PID) controller"
> ~ Abstract

> "it consistently restores prices to the anchor interval in the presence of exogenous disturbances"
> ~ Abstract

## Significance

- Adds a control-theory design to the vault's algorithmic stablecoin coverage, alongside the oracle-driven Dexy design.
- The ideal-market caveat limits its weight for regulatory analysis of stablecoin stability.
- Offers a counterpoint to reserve-based designs discussed in the stablecoin regulation sources.

## Related

- [[10_Sources/Academia/arXiv-2610-03841-Dexy-Algorithmic-Central-Bank-Stablecoin]] - another algorithmic stablecoin design with central-bank-style interventions.
- [[10_Sources/Academia/arXiv-2609-18949-StableEval-Arena-Stablecoin-Stability-Benchmark]] - benchmark for predicting stablecoin peg deviations.
