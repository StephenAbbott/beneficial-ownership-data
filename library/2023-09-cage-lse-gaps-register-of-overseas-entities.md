---
title: "Catch me if you can: Gaps in the Register of Overseas Entities"
authors: ["Arun Advani", "Cesar Poux", "Anna Powell-Smith", "Andy Summers"]
publisher: "CAGE, University of Warwick (Working Paper No. 680) and LSE International Inequalities Institute"
date: 2023-09
type: report
event: ""
source_url: "https://warwick.ac.uk/fac/soc/economics/research/centres/cage/publications/workingpapers/2023/catch_me_if_you_can_gaps_in_the_register_of_overseas_entities/"
licence: "none stated"
file_in_repo: false
countries: [GB]
topics: [Register of Overseas Entities, property, land registration, trusts, partnerships, corporate beneficial owners, thresholds, non-compliance, data matching, identifiers, ECCTA, PSC register]
added: 2026-12-20
---

# Catch me if you can: Gaps in the Register of Overseas Entities

CAGE Working Paper No. 680, September 2023, published by the LSE
International Inequalities Institute and CAGE Warwick.
[PDF](https://warwick.ac.uk/fac/soc/economics/research/centres/cage/manage/publications/wp680.2023.pdf).
No licence is stated, so the PDF is not republished here. Analysis reflects
the position at 1 August 2023.

Authors: Arun Advani (Warwick Economics, CAGE, IFS, III), Cesar Poux (LSE
III), Anna Powell-Smith (Visiting Fellow, LSE III; Director, Centre for
Public Data), Andy Summers (LSE Law, III, IFS). The acknowledgements thank,
among others, Ben Cowdock (TI-UK) and Stephen Abbott Pugh (Open Ownership)
for comments.

## Summary

Tests whether the UK Register of Overseas Entities (ROE), introduced in
2022 to "require anonymous foreign owners of UK property to reveal their
real identities", does so. Matching Companies House ROE data to HM Land
Registry's Overseas Companies Ownership Data (OCOD), it finds that for 71%
of the 152,000 properties in England and Wales held by overseas entities,
essential beneficial ownership information is missing or not public. The
causes are mainly gaps in the law's scope, not just non-compliance. Ten
recommendations are aimed at the Economic Crime and Corporate Transparency
Bill (ECCTB).

## Key findings

- **Scope of the test.** The paper asks whether all beneficial owners *of
  the property* are *publicly accessible*, and counts only people with a
  right to benefit; an entity that registers only controllers is treated as
  having no valid beneficiary. On the government's narrower reading (owners
  of the entity, trust data for government only), essential information is
  still missing even for government for about 38% of in-scope overseas
  entities (31% of properties).
- **Gap 1, failures to register.** 10% of properties (15,000) can't be
  matched to any ROE record. 4–7% (2,000–6,000) is poor matching or stale
  data; 6–9% (9,000–13,000) appear owned by entities that failed to
  register. At entity level, at least 3,400 overseas entities (12%) and up
  to 4,900 (17%) have not registered. 5,500 OCOD proprietors are unmatched;
  1,900 titles (300 proprietors) predate the 1 January 1999 cut-off and are
  out of scope.
- **No shared identifier.** Companies House and Land Registry data share no
  identifier, so matching is by name and country of incorporation; a manual
  sample matched 13 of 100 unmatched proprietors. The ECCTB makes overseas
  entities report title numbers but withholds them from the public register,
  although OCOD already publishes them.
- **Gap 2, no beneficial owners.** 10% of overseas entities (11,000
  properties) register none, mostly by stating that none were identified,
  a statement the verification process does not check. Only 31 of these are
  listed on a regulated market. A further 1,800 entities (7,300 properties)
  report only controllers. Under a 25% threshold, five people with 20% each
  would all go unregistered.
- **Gap 3, trusts.** At least 27% of overseas entities (69,000 properties)
  are in a trust structure, and all trust information is withheld from the
  public. At least 3% (18,000 properties) act as trustees, where trust
  information is not reported to Companies House; for about 17,000 of those
  properties it is reported to no arm of government.
- **Gap 4, partnerships.** At least 2% of overseas entities (2,400
  properties) are in unincorporated partnerships; for 15% (400 properties)
  the entity itself seems to be a partner and no partner is identified.
- **Gap 5, corporate beneficial owners.** 34% of overseas entities (69,000
  properties) report at least one corporate beneficial owner. Where that
  owner is itself a registered overseas entity (3,700 entities), its own
  owners can't be obtained in 77% of cases. 11% rely on the PSC register,
  which did not verify entries or show nominees. In a further 17% (8,000
  properties) there is no valid ground for the corporate registration. In
  19% of cases the UK company number given for a corporate owner is
  invalid, and the PSC register's `legal_authority` field held 789 distinct
  values for 3,098 companies.
- **Updates.** Overseas entities update only every 12 months, so a new
  owner can be unpublished for almost a year.

## Recommendations

1. Publish the title numbers of properties held by registered overseas
   entities.
2. Notify and publish updates more often (outside the 12-month cycle when
   a new beneficial owner becomes registrable).
3. Targeted and random compliance checks, modelled on HMRC.
4. Cut the threshold from 25% to 5%.
5. Require beneficial owners to report the size of their shareholding.
6. Publish trust information, subject to the protection regime (Lord
   Agnew's amendment).
7. Require trust information where the overseas entity is trustee or
   nominee.
8. Require partnership information, including all other partners.
9. Make PSC-register nominees and trustees say on whose behalf they act
   (Lord Vaux's amendment).
10. Require the statutory ground on which a corporate entity is registered
    as a beneficial owner.

The paper also argues that titles acquired before 1999 should be brought
into scope.

## Countries covered

- GB: England and Wales (OCOD covers only these); about 1,000 registered
  overseas entities own titles only in Scotland; Northern Ireland publishes
  no equivalent of OCOD.

## Notes

Our own comments:

- Data and method: Companies House Basic Data Product and PSC data product
  (the ROE is not a separate dataset; overseas entities sit in these),
  OCOD, and BvD Orbis for listing status; titles converted to properties
  with the Bourne, Ingianni and McKenzie (2023) algorithm. Appendix A maps
  PSC `kind` and `natures_of_control` values to the paper's variables,
  useful for anyone mapping ROE data to BODS.
- Several gaps are data-model gaps BODS can express: share percentages
  (recommendation 5), nominee and trustee capacity (7, 9), the basis on
  which an entity is recorded as an owner (10), and a statement that no
  beneficial owner was identified (in BODS v0.4, a relationship whose
  interested party is unspecified, with a reason). The missing shared
  identifier is the same join problem the skill describes for procurement
  data.
- The ECCTB became the Economic Crime and Corporate Transparency Act 2023.
  How far the recommendations were adopted is not checked here; see the
  skill's `references/regulatory-context.md` for the current UK position.
- Related: [International Tax Observatory, Enforcement and evasion in BO
  registers (UK)](2026-09-ito-enforcement-and-evasion-bo-registers-uk.md),
  by Bomare and Collin, both thanked as reviewers of this paper.
