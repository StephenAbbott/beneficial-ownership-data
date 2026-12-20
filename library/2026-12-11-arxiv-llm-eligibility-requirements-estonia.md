---
title: "Open for all, fit for one: LLM-embeddings of procurement eligibility requirements as ex-ante corruption risk signal"
authors: ["Andrea Longobucco", "Federico Ravenda", "Felix Alshut", "Mihaly Fazekas", "Javier Garcia-Bernardo", "Daniele Montagnani", "Andrea Raballo", "Antonietta Mira", "Joras Ferwerda"]
publisher: "arXiv (preprint, cs.AI)"
date: 2026-12-11
type: article
event: ""
source_url: "https://arxiv.org/abs/2612.19432"
licence: "CC BY 4.0"
file_in_repo: true
countries: [EE]
topics: [procurement, single bidding, corruption risk, LLM embeddings, ESPD, related evidence]
added: 2026-12-20
---

# Open for all, fit for one: LLM-embeddings of procurement eligibility requirements as ex-ante corruption risk signal

Andrea Longobucco, Federico Ravenda, Felix Alshut, Mihaly Fazekas, Javier
Garcia-Bernardo, Daniele Montagnani, Andrea Raballo, Antonietta Mira and
Joras Ferwerda (Utrecht University, Università della Svizzera italiana,
Central European University). arXiv:2612.19432v1, 11 December 2026. A
preprint, not yet peer reviewed. Funded by the EU Horizon Europe BridgeGap
project. Copy in this folder under CC BY 4.0:
[PDF](2026-12-11-arxiv-llm-eligibility-requirements-estonia.pdf).

**Related procurement evidence, not beneficial ownership evidence:** the
paper does not mention beneficial ownership. It is catalogued because it
gives a procurement red flag that could sit beside the BO indicators in
[2026-05-05-ejcpr-bo-data-procurement-risk-six-countries.md](2026-05-05-ejcpr-bo-data-procurement-risk-six-countries.md).

## Summary

Tests whether tenders that will end with a single bid, a common corruption
red flag, can be spotted when the call for tenders is published, from the
eligibility requirements alone. Uses 4,718 Estonian open, single-lot
procedures (2019–2022), embedding the text of each tender's unfilled
European Single Procurement Document (the *hankepass*) with
Qwen3-Embedding-8B, and training classifiers on earlier years to test on
2020–2022. Text embeddings beat structured data, most of all within a sector.

## Key findings

- **Gain from text (Tables 2–3 and Conclusion):** mean ROC-AUC rises from 0.770 (structured
  data) to 0.786 (embeddings) and 0.789 (both). Within the same sector, where
  structured data cannot discriminate, embeddings add up to 0.25. Gains are
  largest in services; significant from 2021 after multiple-testing
  correction.
- **Screening value:** of the tenders flagged as highest risk, 45% received a
  single bid, against 17% at random; on average 2.6 times better than random
  selection.
- **Zero-shot LLMs do not work:** Gemma 3 (4B) scored a mean AUC of 0.485 and
  DeepSeek-V4.1-Flash 0.534. LLMs help by encoding documents for a trained
  model, not by judging risk directly.
- **Data (pp 4–5):** 26,486 Estonian tenders from opentender.eu, linked to the
  Estonian Public Procurement Register (riigihanked.riik.ee) through its
  monthly XML open data and public REST API; 18,476 could be linked; 17.1% of
  the final sample got a single bid.
- **Limits (p 11):** single bidding shows low competition, not necessarily
  corruption; the period includes Covid; Estonia is small and low-corruption,
  so results may not transfer. Because the ESPD is standard across the EU,
  the method could be applied wherever tender documents are published at
  scale.

## Countries covered

- Estonia: chosen as a highly digitised country with free, comprehensive
  access to procurement documents.

## Notes

Our comments:

- No ownership data is used. A natural next step, not in the paper, would be
  to combine this ex-ante tender flag with ex-post supplier flags from
  Estonia's BO data, which the companion paper found has the only unique BO
  identifier of its six countries.
- A preprint: check for a peer-reviewed version before citing figures as
  final.
