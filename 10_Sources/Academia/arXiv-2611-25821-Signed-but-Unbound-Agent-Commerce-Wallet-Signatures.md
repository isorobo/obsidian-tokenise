---
type: source
title: 'Signed but Unbound: The Authority Gap Between Agent Commerce Mandates and Crypto Wallet Signatures'
authors:
- Shengwei You
- Aditya Joshi
- Andrey Kuehlkamp
- Jarek Nabrzyski
organisation: arXiv
source_type: paper
venue: arXiv (cs.CR)
year: 2026
date_published: '2026-11-19'
url: https://arxiv.org/abs/2611.25821
doi: '10.48550/arXiv.2611.25821'
jurisdiction:
- INTL
domain:
- stablecoins
- agentic-ai
- finance
doctrine: []
instrument:
- stablecoin-fiat
register_section: ''
status: draft
created: 2026-11-22
tags:
- source
- agent-commerce
- wallet-signatures
- usdc
watchlist_channel: arxiv-q-fin-rwa
topic:
- topic/finance/stablecoins
- topic/agentic-ai
wiki_indexed: '2026-11-21T17:09:07Z'
wiki_hash: 3cc1c1b39e9f2892d63337ef023f4e1ba1a5bdd3cec2e8a70238c8d21958e971
wiki_role: wiki
---

# Signed but Unbound: The Authority Gap Between Agent Commerce Mandates and Crypto Wallet Signatures

## Citation

You, Shengwei; Joshi, Aditya; Kuehlkamp, Andrey; Nabrzyski, Jarek. "Signed but Unbound: The Authority Gap Between Agent Commerce Mandates and Crypto Wallet Signatures". arXiv, 19 November 2026. https://arxiv.org/abs/2611.25821.

## One-line summary

Stablecoin wallet signatures often authorise more than the payment mandate an AI agent's commerce protocol specifies, and a signed-nonce design (MandateLock) closes the gap.

## Key claims

- The paper defines nine constraint classes describing the gap between what a commerce protocol specifies and what a wallet signature enforces.
- It derives them for 12 authorization configurations, including Coinbase's deployed Commerce Payments Protocol.
- Of 26,653 sampled USD Coin authorizations redeemed on Base, 98.7% followed a path that any holder of the signature could redeem.
- A controlled comparison found that putting the payment terms in the signed nonce binds the order.
- MandateLock, a minimal implementation for immediate payments, rejected all 10,800 altered mandates on deployed token code and accepted signatures from two independent signers, at 25% more gas than a recipient-only transfer.

## Excerpts

> "The token contract enforces the fields the wallet signs."
> ~ Abstract

> "All 31,800 trials on local copies of deployed contract code match the derivation."
> ~ Abstract

## Significance

- Shows a concrete authority and control gap in agentic stablecoin payments, relevant to custody and control doctrine.
- Extends the agent-payment sources with measured evidence from deployed USDC authorizations.
- Companion paper by the same authors (2611.24989) supplies the wallet-side checker.
- Read from the arXiv abstract page only; the full text is unread.

## Related

- [[10_Sources/Academia/arXiv-2611-24989-Signed-Valid-Unauthorized-Authority-Closure]] - Companion paper on authority closure.
- [[10_Sources/Academia/arXiv-2604-03733-SoK-Blockchain-Agent-to-Agent-Payments]] - Survey of agent-to-agent payments.
- [[10_Sources/Academia/arXiv-2605-00071-Compliance-Aware-Agentic-Payments-Stablecoin-Rails]] - Compliance controls for agentic stablecoin payments.
