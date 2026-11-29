---
type: source
title: 'Defending the Peg: Real-Time Dynamic Protection and Anomaly Detection in DeFi Stablecoins'
authors:
- Hengxing Zeng
- Shipeng Ye
- Xiaoqi Li
organisation: arXiv
source_type: paper
venue: arXiv cs.CR
year: 2026
date_published: '2026-08-26'
url: https://arxiv.org/abs/2608.25600
doi: '10.48550/arXiv.2608.25600'
jurisdiction:
- INTL
domain:
- stablecoins
- defi
doctrine: []
instrument: []
register_section: ''
status: draft
created: 2026-11-29
tags:
- source
- stablecoin-security
- anomaly-detection
- flash-loan
- arxiv
watchlist_channel: arxiv-q-fin-rwa
topic:
- topic/finance/stablecoins
- topic/blockchain-settlement
wiki_indexed: '2026-11-28T17:09:14Z'
wiki_hash: f3db954c1c3e194d48577adcf46880cf1cde502cd26549625180ea6a9431c919
wiki_role: wiki
---

# Defending the Peg: Real-Time Dynamic Protection and Anomaly Detection in DeFi Stablecoins

## Citation

Hengxing Zeng, Shipeng Ye, Xiaoqi Li. "Defending the Peg: Real-Time Dynamic Protection and Anomaly Detection in DeFi Stablecoins". arXiv cs.CR, 26 August 2026. https://arxiv.org/abs/2608.25600.

## One-line summary

Reviews 12 real-world stablecoin security incidents and proposes a Bi-LSTM on-chain anomaly detector as a real-time defence for DeFi stablecoin pegs.

## Key claims

- The paper analyses common attack vectors in stablecoin environments and proposes a real-time dynamic defence architecture.
- It reviews 12 real-world security incidents to explain high-risk patterns such as reentrancy attacks, oracle manipulation and composite flash loan attacks.
- It builds a real-time anomaly detection model using multi-dimensional on-chain temporal features and a Bi-LSTM.
- It reports 96.61% classification accuracy and 97.70% average recall on malicious attack samples.
- It reports single-inference latency of 1.5 to 2.8 ms (abstract page read; full text unread, and the metrics are the authors' own).

## Excerpts

> "utilizing multi-dimensional on-chain temporal features and the Bi-LSTM algorithm"
> ~ Abstract

> "By analyzing 12 real-world security incidents, we elucidate the underlying mechanisms of high-risk patterns"
> ~ Abstract

## Significance

- Adds the technical-security side of peg risk, which the regulatory sources treat mainly through reserves and redemption.
- The detector results come from the authors' attack samples and are not independently validated.
- Useful for the vault's DeFi and stablecoin-risk threads alongside the depeg contagion and quantum-era papers.

## Related

- [[10_Sources/Academia/arXiv-2606-07442-Tracing-Stablecoin-Contagion-USDC-Depeg-SVB]] - empirical depeg contagion study.
- [[10_Sources/Academia/arXiv-2610-02435-SoK-Stablecoins-Quantum-Era]] - another stablecoin security survey.
- [[10_Sources/Academia/arXiv-2609-18949-StableEval-Arena-Stablecoin-Stability-Benchmark]] - peg deviation prediction benchmark.
