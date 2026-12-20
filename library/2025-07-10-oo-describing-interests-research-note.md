---
title: "Describing interests: Research note"
authors: ["Tim Davies", "Peter Low"]
publisher: "Open Ownership"
date: 2025-07-10
type: report
event: ""
source_url: "https://www.openownership.org/en/publications/describing-interests-research-note/"
licence: "CC BY 4.0 (Open Ownership website: \"unless otherwise noted\"; the PDF states no licence of its own)"
file_in_repo: true
countries: [VG, CA, CO, GH, PH, PT, ZA, GB, ZM, CL, EU]
topics: [BODS, interest types, interest modelling, codelists, BODS v1.0, FATF guidance, AMLR, OECD CRS, nominees, data model]
added: 2026-12-20
---

# Describing interests: Research note

Open Ownership research note, dated June 2025 in the PDF and published on
the website on 10 July 2025. 10 pages. PDF in this folder:
[`2025-07-10-oo-describing-interests-research-note.pdf`](2025-07-10-oo-describing-interests-research-note.pdf)
(original: https://www.openownership.org/documents/959/oo-research-report-describing-interests-2025-06.pdf).
Companion piece: Peter Low's blog post "What makes a beneficial owner?
Exploring global differences" (10 July 2025).

## Summary

Research for BODS interest modelling (data-standard issue #466, towards
BODS v1.0). It reviews how laws and disclosure forms categorise the
relationship between a beneficial owner and a legal vehicle, looks at
user needs, weighs three modelling options, and proposes replacing the
`interestType` codelist with a small object made of a local title, a
required high-level class and an optional mechanism.

## Key findings

- **Supply.** Legislation from ten countries (BVI, Canada, Colombia,
  Ghana, the Philippines, Portugal, South Africa, the UK, Zambia; Chile's
  procurement register too), forms from five, plus FATF, OECD and EU
  rules. Little standardisation: the OECD CRS has a strict hierarchy of
  control; the AMLR adds benefit (shares of profits, internal resources,
  liquidation balance); FATF guidance yields at least 24 interest types
  and invites countries to add more.
- **Most laws cover** shareholding, voting rights and some form of control,
  but most also have at least one type found nowhere else: the BVI's
  "creditor who appoints the receiver", Colombia's "conditional
  beneficiary", Ghana's right to change the business plan.
- **Mapping problems.** Compound categories (the Philippines' control
  "alone or together with others, through any contract, understanding,
  relationship, intermediary or tiered entity", echoing FATF) can't be
  mapped to one BODS type; family aggregation, partners, liquidators,
  executors, rights to appoint a CEO, non-profit benefit and control of
  shares without ownership fit poorly.
- **Forms collect less than laws define.** Often a name and a tick box.
  If BODS demanded precise criteria it would either burden collection or
  overstate precision.
- **Demand.** A common model helps communication and visualisation,
  interoperability (import without manual mapping), querying (e.g. only
  control relationships) and shaping implementation (Sinar Project's
  Malaysia comment on #466 is quoted).
- **Expansion and reduction.** "Control via arrangement" or "jointly with
  family" could be modelled as a chain through an unknown intermediary or
  as a single interest. Rules to reduce chains to one indirect interest,
  or expand one into a chain, could help simplification (#737).
- **Options discounted.** An exhaustive codelist (by jurisdiction, like
  ISO 20275 ELF codes, or mapped across jurisdictions; closed, open or a
  self-service registry), a hierarchical codelist, and classification tags
  (tested on Colombia's eight 5% categories; forms don't support the tags
  and the list keeps growing).
- **Preferred option.** Replace `type` with an object: `title` (local name
  of the interest), `class` (required, 1..n, e.g. control, economic
  benefit, other benefit), `mechanism` (optional, 1..n, e.g.
  shareholding, role, contract, arrangement, family, other) and
  `description`. Publishers document the interest objects their
  jurisdiction uses. Could be a major-version replacement, or a minor
  version that deprecates `type`. Where `share` and
  `beneficialOwnershipOrControl` sit needs more thought. A harvesting
  service could report the titles in use by jurisdiction.
- **Policy, not only data.** Codelists can't align the legal meaning of
  interests across jurisdictions; harmonisation needs legislative change.

## Countries covered

- The ten jurisdictions and four international frameworks listed above.

## Notes

Our own comments:

- This is the research behind data-standard #466 (interest modelling).
  The skill's #466 section summarises the preferred option.
- The workbook it cites, "Interest Modelling - Codelist Exploration", is a
  Google Sheet; the link in the PDF was not checked here.
