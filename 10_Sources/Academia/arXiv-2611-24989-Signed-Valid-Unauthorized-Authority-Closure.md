---
type: source
title: 'Signed, Valid, and Unauthorized: Authority Closure at the Trust Boundary Between Agent Commerce Protocols and Crypto Wallets'
authors:
- Shengwei You
- Aditya Joshi
- Andrey Kuehlkamp
- Jarek Nabrzyski
organisation: arXiv
source_type: paper
venue: arXiv (cs.CR)
year: 2026
date_published: '2026-11-18'
url: https://arxiv.org/abs/2611.24989
doi: '10.48550/arXiv.2611.24989'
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
- authority-closure
- x402
watchlist_channel: arxiv-q-fin-rwa
topic:
- topic/finance/stablecoins
- topic/agentic-ai
wiki_indexed: '2026-11-21T17:09:07Z'
wiki_hash: b6bba4484078b66e87b3a86886013db5cf6604638d6b60635ffa23aa7d39c404
wiki_role: wiki
---

# Signed, Valid, and Unauthorized: Authority Closure at the Trust Boundary Between Agent Commerce Protocols and Crypto Wallets

## Citation

You, Shengwei; Joshi, Aditya; Kuehlkamp, Andrey; Nabrzyski, Jarek. "Signed, Valid, and Unauthorized: Authority Closure at the Trust Boundary Between Agent Commerce Protocols and Crypto Wallets". arXiv, 18 November 2026. https://arxiv.org/abs/2611.24989.

## One-line summary

The paper defines authority closure for signed wallet objects and presents Closure, a wallet-side checker that flags objects permitting transfers beyond a buyer's mandate in stablecoin agent commerce.

## Key claims

- Agent commerce protocols let software agents pay with stablecoins.
- Authority closure is the set of transfer sequences that a holder of a signed wallet object could enable.
- Closure is a wallet-side checker covering 13 families of signed objects.
- The evaluation used 2,130 generated objects and 62,979 execution programs.
- Closure rejected all 1,680 objects with an observed violation and accepted the other 450.
- In two local checkouts of the x402 reference client, approved payments settled and out-of-mandate requests were refused before signing.

## Excerpts

> "Agent commerce protocols let software agents pay with stablecoins."
> ~ Abstract

> "A wallet object respects the mandate when every such sequence meets the buyer's constraints."
> ~ Abstract

## Significance

- Offers a formal control test for delegated stablecoin payments by AI agents.
- Links the agent-payment protocol literature to wallet-level enforcement, a control and authority question.
- Companion to 2611.25821 by the same authors, which measures the gap on deployed USDC authorizations.
- Read from the arXiv abstract page only; the full text is unread.

## Related

- [[10_Sources/Academia/arXiv-2611-25821-Signed-but-Unbound-Agent-Commerce-Wallet-Signatures]] - Companion paper by the same authors.
- [[10_Sources/Academia/arXiv-2610-22899-Provable-Authority-Protocol-Agentic-Transactions]] - Verifiable authority resolution for agentic transactions.
- [[10_Sources/Academia/arXiv-2608-30519-Authority-Inference-Separation-Agentic-Finance]] - Authority separation in agentic finance.
