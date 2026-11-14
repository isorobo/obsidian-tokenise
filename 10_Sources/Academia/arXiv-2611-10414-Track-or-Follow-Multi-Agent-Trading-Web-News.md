---
type: source
title: 'Track or Follow? A Jev-Compatible Multi-Agent Trading System When Web News Lags the Market'
authors:
- Yebo Feng
- Guangyan Gan
- Liangrui Pan
- Ruichao Liang
- Cong Wu
- Jiahua Xu
- Yang Liu
organisation: arXiv
source_type: paper
venue: arXiv (cs.CL)
year: 2026
date_published: '2026-11-07'
url: https://arxiv.org/abs/2611.10414
doi: '10.48550/arXiv.2611.10414'
jurisdiction:
- INTL
domain:
- agentic-ai
- llm-trading
doctrine: []
instrument: []
register_section: ''
status: draft
created: 2026-11-15
tags:
- source
- llm-trading
- multi-agent
- web-news
- adversarial-attacks
watchlist_channel: arxiv-q-fin-rwa
topic:
- topic/agentic-ai
wiki_indexed: '2026-11-14T17:13:34Z'
wiki_hash: 65989605f96d1eec5eee75dbd65b11a49ee32207dafb59d969877fed8f624ac0
wiki_role: wiki
---

# Track or Follow? A Jev-Compatible Multi-Agent Trading System When Web News Lags the Market

## Citation

Yebo Feng, Guangyan Gan, Liangrui Pan, Ruichao Liang, Cong Wu, Jiahua Xu and Yang Liu. "Track or Follow? A Jev-Compatible Multi-Agent Trading System When Web News Lags the Market". arXiv (cs.CL), 7 November 2026. https://arxiv.org/abs/2611.10414.

## One-line summary

A multi-agent LLM trading system is used to test whether LLM judgments of Web news track the market's reaction to an event or merely follow the price move the news reports.

## Key claims

- The authors build a multi-agent trading system whose agents share only point-in-time stores and answer typed questions through Jev, a hosted typed decision model.
- Code sets every position under a proved bound on how far text can move it.
- In a hash-committed test, item judgments track announcement-window abnormal returns (weekly Spearman 0.119), and event types agree with issuers' 8-K filings (AUC 0.833).
- 72% of earnings news items appear after the issuer's filing, and contributor-written items often report the price move.
- From the first trade after publication the association falls to 0.023, and the weekly confirmatory test detects no rank information over code-only features.
- Under attack, decision cards traced 88% of successful attacks to the planted item.
- The authors propose that market-graded tests of Web-text readers report the criterion from publication, not only from the event.

## Excerpts

> "LLM agents increasingly trade on the Web news they read,"
> ~ Abstract

> "We ask whether LLM judgments of Web news track the market's reaction to the reported event or follow it."
> ~ Abstract

> "Under attack, decision cards traced 88% of successful attacks to the planted item."
> ~ Abstract

## Significance

- The paper evaluates LLM trading agents on equity news, so it sits on the agentic-trading side of the vault rather than the tokenisation side.
- It supplies evidence on the reliability and attack surface of news-reading agents, which bears on governance questions for agentic finance.
- Only the abstract page was read (via a text proxy); the full paper is unread, so method details are not verified.

## Related

- [[10_Sources/Academia/arXiv-2605-19337-Agentic-Trading-LLM-Agents-Financial-Markets]] - survey of LLM agents in financial markets
- [[10_Sources/Academia/arXiv-2610-26324-Control-Layer-Rule-Following-Trading-Agents]] - control layer for rule-following trading agents
- [[10_Sources/Academia/arXiv-2609-05663-What-LLM-Trading-Agents-Do-in-Production]] - production record of LLM trading fleets
