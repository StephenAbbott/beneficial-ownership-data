---
title: "Enforcement and Evasion in Beneficial Ownership Registers: Evidence from the UK"
authors: ["Jeanne Bomare", "Matthew Collin", "Eva Nappert"]
publisher: "International Tax Observatory (Research Note nº12)"
date: 2026-09
type: report
event: ""
source_url: "https://taxobservatory.world/publication/enforcement-and-evasion-in-beneficial-ownership-registers-evidence-from-the-uk/"
licence: "none stated"
file_in_repo: false
countries: [GB]
topics: [verification, identity verification, Companies House, PSC register, ECCTA, confirmation statements, avoidance, ACSPs, gatekeepers, risk signals]
added: 2026-12-16
---

# Enforcement and Evasion in Beneficial Ownership Registers: Evidence from the UK

International Tax Observatory, Research Note nº12, September 2026. 28 pages
with appendix. Funded by Research Council of Norway grant 352151
("Investigative Economics and Illicit Finance").
[PDF](https://taxobservatory.world//www-site/uploads/2026/09/Enforcement-and-Evasion-in-Beneficial-Ownership-Registers-Evidence-from-the-UK.pdf).
No licence is stated, so the PDF is not republished here.

Summarised by the authors on the LSE Inequalities blog, 16 December 2026:
[Closing the loopholes: how to make beneficial ownership verification work](https://blogs.lse.ac.uk/inequalities/2026/12/16/closing-the-loopholes-how-to-make-beneficial-ownership-verification-work/)
(© LSE; views are the authors').

Authors: Jeanne Bomare (LSE International Inequalities Institute; Skatteforsk),
Matthew Collin (International Tax Observatory; Skatteforsk), Eva Nappert
(International Tax Observatory).

## Summary

The first quantitative study of how UK companies responded when Companies
House identity verification became mandatory on 18 November 2025. Using the
staggered roll-out (each company's duty is triggered by its own
confirmation statement cycle) as a regression discontinuity, it finds that
verification rose sharply, but that companies also used early confirmation
statement filing to put verification off by up to a year, and that delegated
verification of foreign-resident owners is concentrated among higher-risk
Authorised Corporate Service Providers (ACSPs).

## Key findings

- **Compliance.** Being subject to the mandate raised the probability that a
  PSC who is also a director had verified by **46.2 percentage points** (as
  of July 2026); for directors, by **12.8 to 53.0 points** depending on
  specification. PSC verification was below 5% before the cutoff and about
  50% after it. Effect largest for UK PSCs (47.1 pp), smaller for foreign PSCs
  (30.4 pp), tax-haven PSCs (39.9 pp) and China-resident PSCs (26.7 pp).
- **Verification rates by residence (Appendix Table 2).** UK-resident PSCs
  over 62% verified; PSCs resident in Pakistan, Morocco, Egypt and China
  among those below 50%.
- **Avoidance: early filing.** A confirmation statement can be filed before
  its 14-day window opens; filing one before 18 November 2025 reset the
  cycle and deferred directors' verification by up to 12 months. Companies
  subject to the mandate were **5.4 to 12.6 points** more likely to file
  early (RD; headline 12.3 pp: under 10% filed early before the cutoff, over
  17% just after). Difference-in-differences: +7.48 pp (p < 0.001). Applied to
  the ~442,000 firms in the treatment window, **at least 33,000 firms** used
  early filing to delay verification, an underestimate. Dormant companies
  slightly more likely (8.78%). Subgroup estimates (Appendix Table 5) are
  bandwidth-sensitive but larger for officers from China and from tax havens.
  A placebo cutoff a year earlier (18 Nov 2024) shows no comparable jump.
- **Definition used.** Early filing = a confirmation statement filed before
  the start of the company's scheduled filing window (the anniversary of the
  previous confirmation statement date). Treatment was assigned from a July
  2025 register snapshot, before the policy details were announced (1 August
  2025), so it cannot be gamed.
- **Delegated verification (ACSPs).** Risk score per ACSP = percentile rank of
  the share of companies at its registered address that were involuntarily
  struck off or moved to the Companies House default address. The
  highest-risk decile (at least 22.6% of associated companies with either
  outcome) handled **40.7%** of delegated verifications of foreign-resident
  PSCs, against **10.0%** for UK-resident PSCs. Descriptive, not causal.
- **Data.** Companies House register snapshots (2022–2026, nearest to July);
  the PSC bulk data carries verification status, but director verification
  had to come from the rate-limited public API.
- **Context cited.** Four UK LLPs used in the Azerbaijani Laundromat (USD 2.9bn,
  2012–2014); Global Witness 2018 on PSC red flags; Tax Policy Associates 2025
  on companies with no UK director; the February 2026 shutdown of a "business
  factory" registering companies for China-based clients.

## Recommendations

1. **Treat strategic early filing as a risk signal for enforcement.** Not every
   early filer is suspicious, but companies that filed early after the policy
   became known should be a priority compliance cohort, with closer scrutiny
   of later changes to directors, PSCs, addresses, ACSP involvement and
   ownership structure, prioritised where early filing coincides with other
   red flags (foreign corporate chains, nominee-like individuals, high-volume
   officers, tax-haven links, mega addresses).
2. **Monitor ACSPs as delegated verifiers**: verification volumes, error and
   rejection rates, links to higher-risk companies.
3. **Complement identity verification with risk-based monitoring of ownership
   patterns.** Verification confirms who a person is, not that they are the
   true beneficial owner.

## Countries covered

- GB: the whole note. LLPs, limited partnerships and officers of corporate
  directors were outside the first wave of verification and outside the study.

## Notes

Our own comments:

- OpenCheck's Companies House adapter already reads each PSC's and officer's
  `identity_verification_details` (Phase 203) and the CS01 / LLCS01
  confirmation statements in filing history, so the early-filing pattern can
  be tested company by company. Tracked on the OpenCheck Notion ticket
  "Consider an early filing risk signal" (16 Dec 2026).
- The UK transition period for existing officers ends in November 2026, so a
  company that filed early in autumn 2025 should have come due again by now.
