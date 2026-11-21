---
type: source
title: 'The Only Edge Was Memorized in Training: LLM Trading Agents Around Earnings and Bad News'
authors:
- Jackson Wang
organisation: arXiv
source_type: paper
venue: arXiv (cs.AI)
year: 2026
date_published: '2026-11-17'
url: https://arxiv.org/abs/2611.22177
doi: '10.48550/arXiv.2611.22177'
jurisdiction:
- US
domain:
- llm-trading
- agentic-ai
- finance
doctrine: []
instrument: []
register_section: ''
status: draft
created: 2026-11-22
tags:
- source
- llm-trading
- look-ahead-bias
- earnings
watchlist_channel: arxiv-q-fin-rwa
topic:
- topic/agentic-ai
- topic/finance
wiki_indexed: '2026-11-21T17:09:07Z'
wiki_hash: 4f7a489b9a9bb56089ab666f9a11e9d9d230fd42b567b0eca7e9d56b7e4c0860
wiki_role: wiki
---

# The Only Edge Was Memorized in Training: LLM Trading Agents Around Earnings and Bad News

## Citation

Wang, Jackson. "The Only Edge Was Memorized in Training: LLM Trading Agents Around Earnings and Bad News". arXiv, 17 November 2026. https://arxiv.org/abs/2611.22177.

## One-line summary

On a look-ahead-free benchmark, no LLM trading agent beat simple baseline bets around earnings and bad news, and the apparent gains came from memorised training data.

## Key claims

- The benchmark covers 598 earnings announcements and 409 bad-news drops of large US stocks.
- Five models from four vendors were tested, and none beat the simple bets.
- Before earnings, agents mostly bought and roughly matched the returns of buying before every announcement.
- After bad news, a Gemini-based agent called nearly every price drop an overreaction, and no agent did better than buying all the dips.
- A GPT-based model predicted announcement direction from only the ticker and dates at 59.2% before its training cutoff and 53.3% after, which the author attributes to memorisation.

## Excerpts

> "Across five models from four vendors, no agent beat the simple bets."
> ~ Abstract

> "The only gains came from what the models had memorized in training."
> ~ Abstract

## Significance

- Cautions against reading backtested LLM trading results as evidence of agentic edge.
- Relevant to supervisory work on AI in financial markets, where evaluation validity matters.
- Complements the production-record and survey papers on LLM trading already indexed.
- Read from the arXiv abstract page only; the full text is unread.

## Related

- [[10_Sources/Academia/arXiv-2609-05663-What-LLM-Trading-Agents-Do-in-Production]] - Production record of LLM trading agents.
- [[10_Sources/Academia/arXiv-2605-19337-Agentic-Trading-LLM-Agents-Financial-Markets]] - Survey of agentic trading.
- [[10_Sources/Academia/arXiv-2611-10414-Track-or-Follow-Multi-Agent-Trading-Web-News]] - Multi-agent LLM trading system.
