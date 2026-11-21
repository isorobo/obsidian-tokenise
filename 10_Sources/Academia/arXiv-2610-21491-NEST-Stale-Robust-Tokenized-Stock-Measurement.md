---
type: source
title: 'NEST: Stale-Robust Tokenized-Stock Measurement for a Crypto-Treasury LETF Stack'
authors:
- Doohwi Cha
- Minsuk Sung
- Minjae Lee
- Hyeonjun Yeo
- Hanhee Kim
- Seunghan Son
- Donghwa Seo
- Juyeong Lee
organisation: arXiv
source_type: paper
venue: arXiv (q-fin.TR)
year: 2026
date_published: '2026-10-15'
url: https://arxiv.org/abs/2610.21491
doi: '10.48550/arXiv.2610.21491'
jurisdiction:
- INTL
domain:
- finance
- market-structure
doctrine: []
instrument:
- tokenised-equity
register_section: ''
status: draft
created: 2026-11-22
tags:
- source
- tokenized-stocks
- price-discovery
- stale-prices
watchlist_channel: arxiv-q-fin-rwa
topic:
- topic/finance/market-infrastructure
- topic/law/securities
wiki_indexed: '2026-11-21T17:09:07Z'
wiki_hash: 7420473004a1fe8d70bedbc9816635e7cf1d53de218f49026a12233b9abfe9b1
wiki_role: wiki
---

# NEST: Stale-Robust Tokenized-Stock Measurement for a Crypto-Treasury LETF Stack

## Citation

Cha, Doohwi; Sung, Minsuk; Lee, Minjae; Yeo, Hyeonjun; Kim, Hanhee; Son, Seunghan; Seo, Donghwa; Lee, Juyeong. "NEST: Stale-Robust Tokenized-Stock Measurement for a Crypto-Treasury LETF Stack". arXiv, 15 October 2026. https://arxiv.org/abs/2610.21491.

## One-line summary

The paper tests when the price of a tokenised stock carries real measurement information about the next opening gap of its underlying, rather than only a shared price move.

## Key claims

- The authors propose a partial determination index: the squared partial correlation between a token's return and the next opening gap, controlling for public variables.
- The protocol, NEST, separates apparent fit that arises mechanically from shared history from fit that carries conditional measurement value.
- For the MSTRx tracker certificate, a token-only R-squared of 0.916 falls to a modest increment after controlling for Bitcoin, mark age and a pre-09:00 MSTR premarket proxy.
- After those controls the token explains about 15.7% of remaining gap variation, and 14.0% to 17.0% under stricter timing variants.
- A trade-level reconstruction on Gate gives 25.2%.
- Under the finite-sample frontier test, NVDAX and AAPLX clear their thresholds, while TSLAX does not.

## Excerpts

> "We develop NEST, a stale-robust protocol that separates this shared-history fit from conditional measurement value."
> ~ Abstract

> "An admitted mark updates, rather than replaces, BTC-unit exposure diagnostics for the BTC-MSTR-LETF chain."
> ~ Abstract

## Significance

- Rare empirical study of tokenised equities trading outside the underlying's market hours.
- Shows that high apparent fit between token and underlying prices overstates the information a token mark carries.
- Adds a price-discovery angle to the vault's tokenised-equity and real-world-asset liquidity papers.
- Read from the arXiv abstract page only; the full text is unread.

## Related

- [[10_Sources/Academia/arXiv-2610-05873-Token-Transfers-Do-Not-Mean-Liquidity-Tokenized-RWA]] - Liquidity limits of tokenised real-world assets.
- [[10_Sources/Academia/arXiv-2507-14808-Decoding-RWA-Tokenized-US-Treasuries]] - On-chain analysis of tokenised Treasuries.
