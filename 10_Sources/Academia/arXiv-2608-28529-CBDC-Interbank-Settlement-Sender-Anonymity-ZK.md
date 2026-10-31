---
type: source
title: 'Relaxed Sender Anonymity for CBDC Interbank Settlement: A Zero-Knowledge Approach on Permissioned EVM'
authors:
- Pietro Tiberi
- Gabriele Marcelli
- Vitangelo Lasorella
organisation: arXiv
source_type: paper
venue: arXiv (cs.CR, cs.DC)
year: 2026
date_published: '2026-08-28'
url: https://arxiv.org/abs/2608.28529
doi: '10.48550/arXiv.2608.28529'
jurisdiction:
- INTL
domain:
- cbdc
- settlement
- blockchain-settlement
doctrine: []
instrument:
- cbdc-wholesale
register_section: ''
status: draft
created: 2026-11-01
tags:
- source
- cbdc
- zero-knowledge
- interbank-settlement
- hyperledger-besu
watchlist_channel: arxiv-q-fin-rwa
topic:
- topic/finance/cbdc
- topic/blockchain-settlement
wiki_indexed: '2026-10-31T17:11:45Z'
wiki_hash: 0cc5a80fea0ca9e69eea44bd22b95067cc49a4b6239a9bd47d47ec87119abe24
wiki_role: wiki
---

# Relaxed Sender Anonymity for CBDC Interbank Settlement: A Zero-Knowledge Approach on Permissioned EVM

## Citation

Tiberi, Pietro; Marcelli, Gabriele; Lasorella, Vitangelo. "Relaxed Sender Anonymity for CBDC Interbank Settlement: A Zero-Knowledge Approach on Permissioned EVM". arXiv, 28 August 2026 (v1; revised 4 September 2026). https://arxiv.org/abs/2608.28529.

## One-line summary

A confidential interbank settlement protocol for permissioned Ethereum-compatible networks keeps the sending bank visible for compliance while hiding receiver, amount and payload with zero-knowledge proofs.

## Key claims

- The protocol targets wholesale CBDC-style interbank settlement on permissioned EVM networks.
- The initiating institution stays publicly identifiable on-chain, which supports compliance; receiver, amount and business payload are obfuscated.
- The implementation runs on Hyperledger Besu with QBFT consensus.
- The cryptography uses Groth16 zero-knowledge proofs, Poseidon hash commitments and multi-recipient ECIES encryption, with an on-chain NoteRegistry contract.
- The authors report end-to-end settlement in 8 to 16 seconds on a five-node network, with proof verification overhead of about 1 ms.
- The proof-of-concept NoteRegistry uses owner-indexed events, which the authors say production systems could address with uniform event broadcasting.

## Excerpts

> "the initiating institution remains publicly identifiable on-chain"
> ~ Abstract

> "eliminating trusted off-chain custody servers"
> ~ Abstract

## Significance

- Gives a concrete privacy-versus-compliance design point for wholesale CBDC and tokenised-money settlement on permissioned ledgers.
- The "relaxed sender anonymity" choice maps onto supervisory visibility requirements discussed in the IMF CBDC notes.
- Engineering prototype only: no legal analysis of finality or settlement-law treatment.

## Related

- [[10_Sources/International-Agencies/IMF-FTN-2025-Financial-Integrity-Retail-CBDC]] - financial-integrity and privacy trade-offs in CBDC design.
- [[10_Sources/International-Agencies/BIS-WP1280-CBDC-Banks-Disintermediation]] - CBDC and bank intermediation context.
