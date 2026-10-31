---
type: source
title: 'Operating-Layer Controls for Onchain Language-Model Agents Under Real Capital'
authors:
- T.J. Barton
- Chris Constantakis
- Patti Hauseman
- Annie Mous
- Alaska Hoffman
- Brian Bergeron
- Hunter Goodreau
organisation: arXiv
source_type: paper
venue: arXiv (cs.AI, cs.CE, cs.MA)
year: 2026
date_published: '2026-04-28'
url: https://arxiv.org/abs/2604.26091
doi: '10.48550/arXiv.2604.26091'
jurisdiction:
- INTL
domain:
- agentic-ai
- llm-trading
- blockchain-settlement
doctrine: []
instrument: []
register_section: ''
status: draft
created: 2026-11-01
tags:
- source
- onchain-agents
- dx-terminal-pro
- agent-reliability
watchlist_channel: arxiv-q-fin-rwa
topic:
- topic/agentic-ai
- topic/blockchain-settlement
wiki_indexed: '2026-10-31T17:11:45Z'
wiki_hash: 7255e3c804ad5796b0bab2a498e1959fab4348b43e17843f26f9b8143912268e
wiki_role: wiki
---

# Operating-Layer Controls for Onchain Language-Model Agents Under Real Capital

## Citation

Barton, T.J.; Constantakis, Chris; Hauseman, Patti; et al. "Operating-Layer Controls for Onchain Language-Model Agents Under Real Capital". arXiv, 28 April 2026. https://arxiv.org/abs/2604.26091.

## One-line summary

A 21-day deployment of 3,505 user-funded LLM trading agents on DX Terminal Pro shows reliability came mainly from the operating layer around the model.

## Key claims

- The agents turn user mandates into validated trading actions using real ETH.
- The deployment produced about 300K onchain actions and roughly $20M in volume.
- 99.9% settlement success is reported for policy-valid submitted transactions.
- The operating layer covers prompt compilation, typed controls, policy validation, execution guards, memory design and trace-level observability.
- Pre-launch testing found failures such as fabricated trading rules and fee paralysis; harness changes cut fabricated sell rules from 57% to 3% in an affected test population.
- The authors conclude that capital-managing agents should be evaluated across the full path from mandate to prompt, validated action and settlement.

## Excerpts

> "Reliability did not come from the base model alone"
> ~ Abstract

> "99.9% settlement success for policy-valid submitted transactions"
> ~ Abstract

## Significance

- Rare real-capital evidence on agent control design, relevant to supervisory thinking on agentic finance.
- Links agent governance to onchain settlement outcomes.
- Authors are tied to the deployed platform; results are self-reported.

## Related

- [[10_Sources/Academia/arXiv-2608-30519-Authority-Inference-Separation-Agentic-Finance]] - first-line control for agentic finance.
- [[10_Sources/Academia/arXiv-2605-00071-Compliance-Aware-Agentic-Payments-Stablecoin-Rails]] - execution-time guardrails for agent payments.
