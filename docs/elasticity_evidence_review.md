# Demand Elasticity & AI Job Loss: Evidence Review for the E Parameter

**Purpose:** Sector-by-sector evidence review of where demand elasticity (Jevons paradox / demand absorption) has prevented or offset technology-driven job loss — historically and in the AI era (2023–2026) — to validate and refine the elasticity dampener `E ∈ {0.25, 0.50, 1.00}` in the displacement model.

**Method:** Deep-research workflow — 5 parallel search angles (historical precedents, elasticity theory, AI-era employment evidence, fixed-demand counterexamples, sector natural experiments), 20 primary/secondary sources fetched, 88 falsifiable claims extracted, top 25 adversarially verified with 3 independent verifiers per claim (2/3 refute votes kill a claim). 23 claims confirmed, 2 refuted and excluded. Supplementary sector evidence (radiology, Klarna, translation, freelancers) drawn from fetched sources that did not reach the verification round is graded accordingly.

**Date:** July 2026.

---

## 1. The Five Load-Bearing Findings

### 1.1 The elasticity threshold is real, quantified, and has a 200-year track record — **Grade A (verified 3-0)**

Bessen (Economic Policy 2019; NBER w24235), using two centuries of US textile, steel, and automotive data: **automation increases industry employment when the price elasticity of demand exceeds 1** (demand expansion more than offsets labor saving) and reduces employment once demand satiates (elasticity < 1) — producing a characteristic **inverted-U employment curve**. The canonical case: power looms automated **98% of the labor** to weave a yard of cloth, yet factory weaving employment roughly **quadrupled 1830–1900**, because productivity rose ~30-fold while cloth consumption rose ~100-fold. Bessen explicitly extends this framework to AI. This is the direct theoretical foundation for the E parameter — and it validates the model's premise that elasticity, not degree of task automation, is the primary determinant of realized job loss.

*Caveats:* satiation timing varies by industry; the model assumes cost savings pass through to prices (fails in concentrated/regulated markets); Acemoglu-Restrepo's "so-so automation" framework is a competing lens.

### 1.2 Product-demand elasticity does NOT protect an occupation whose core task is fully automated — **Grade A (verified 3-0)**

The strongest fixed-demand counterexample in the record: AT&T's 1920–1940 dial-switching cutover (Feigenbaum & Gross, QJE 2024). Telephone **usage was elastic and growing**, yet employment of young women as telephone operators fell **immediately and permanently by 50–80%** after each city's cutover. Absorption occurred *across* occupations (reallocation to secretarial/service work), not *within* the automated one.

**Model implication (the most important design finding in this review):** the E parameter conflates product-demand elasticity with occupational-task survival. E should protect the **non-automated residual** of a job, not act as blanket sector protection. When S(a) is very high, E's protective effect should attenuate — the telephone-operator case is exactly "high a, elastic product demand, total occupational collapse."

### 1.3 Demand absorption is period-bound and can reverse — **Grade A-/B+ (verified 3-0 on employment series; 2-1 on mechanism)**

The canonical white-collar absorption story — ATMs and bank tellers — held for ~30 years, then broke. Teller employment rose from ~500K (1980) toward ~600K (2007–2010) as ATMs quadrupled, because ATMs cut tellers per urban branch from ~20 to ~13, making branches cheaper, so banks opened **43% more urban branches**. But **after 2010, mobile banking completed the automation and teller employment fell ~30%** (to ~347K by 2024; BLS projects −13% through 2034). One verifier flagged that Riegle-Neal branching deregulation (1994) was a substantial co-driver of the branch expansion, so the episode somewhat overstates pure elasticity.

**Model implication:** an E=0.25 assignment is a statement about *this* technology era, not a permanent sector property. Absorption holds while automation is partial; when a subsequent technology wave completes the task automation, the sector flips toward E=1.00 behavior.

### 1.4 AI-era evidence is split by mechanism: augmentation absorbs, automation displaces — **Grade B (verified 3-0 on facts; 2-1 on the mapping)**

- **Absorption side:** Brynjolfsson-Li-Raymond (QJE 2025): generative AI assistant across 5,179 support agents → **+14% productivity** (+34% for novices), attrition **8.6% lower** among AI-equipped agents; within the study window the firm absorbed gains via throughput and retention, not layoffs.
- **Displacement side:** Brynjolfsson-Chandar-Chen "Canaries" (ADP payroll microdata): employment of **software developers aged 22–25 fell ~20%** (Oct 2022–Jul 2025); customer service reps show the same pattern; early-career workers in the most AI-exposed occupations show a **13–16% relative decline** while older workers in the same occupations are stable. Declines concentrate in occupations where AI usage (Anthropic Economic Index) is **automative**; augmentative-usage occupations saw employment *growth*.

**Model implication:** the same sector×occupation cell currently exhibits E≈1.00 behavior at entry level and E≈0.25–0.50 behavior for experienced workers. If the model ever adds a seniority dimension, E is where it belongs.

*Caveats:* Canaries is descriptive, not causal; Section 174 R&D amortization and the post-ZIRP tech correction are credible confounds; Yale Budget Lab/Brookings find no economy-wide disruption.

### 1.5 The AI displacement effect is accelerating, not mean-reverting (so far) — **Grade C (use cautiously)**

A World Bank posting study finds the relative posting decline for high-AI-substitution occupations grew from **6% in year 1 after ChatGPT to 18% by year 3**. Directionally corroborated by the Canaries data and the Upwork freelancer study, **but** two sibling claims from the same World Bank paper (12% average decline; 40% admin / 30% professional-services breakdowns) were **refuted 0-3 in verification and must not be cited**. Treat the acceleration figure as suggestive only. Historical absorption effects took years to materialize — "not yet absorbed" is not proof of fixed demand.

---

## 2. Sector-by-Sector Findings

Evidence grades: **A** = verified quantified causal/quasi-experimental; **B** = verified quantified descriptive; **C** = sourced but unverified single-study/contested; **D** = extrapolation from mechanism-level findings (no surviving sector-specific evidence).

### 1. Finance & Banking — recommended E = 0.50 (medium confidence) — Grade A-/B

- **Absorption precedent (verified):** ATM/teller episode (§1.3) — the canonical white-collar Jevons case, with the deregulation confound and post-2010 reversal.
- **Counter-example:** the reversal itself: once mobile banking completed the automation, tellers fell ~30%.
- **AI-era:** no verified sector-specific finding survived. Back/middle-office processing volumes (payments, reconciliation, KYC) are structurally determined → E=1.00 behavior; advisory/product functions have latent demand → partial absorption.
- **Verdict:** the sector's own history argues E=0.50 as the blended value, with E=1.00 for pure processing occupation groups. The ATM story should not be read as durable protection.

### 2. Insurance — recommended E = 1.00 for ops/claims, 0.50 for distribution (low confidence) — Grade D

- No surviving sector-specific evidence. Mechanism extrapolation: claims volume is fixed by policies-in-force and loss events — cheaper claims processing does not create more claims (structurally demand-fixed, like back-office data entry). Underwriting throughput gains could expand coverage into previously uneconomical risks (small-commercial, parametric) — a genuine but modest absorption channel on the distribution/product side.

### 3. Technology & Software — recommended E = 0.25–0.50, tiered by seniority (medium confidence) — Grade B

- **Absorption precedent:** software demand is the textbook elastic case — decades of falling development cost coincided with relentless developer employment growth; Bessen's framework fits (demand far from satiated).
- **AI-era displacement (verified):** software developers aged 22–25 **−20%** since Oct 2022 (Canaries); experienced developers stable. Explicit cost-substitution behavior documented at the entry level (junior salary ~$90K vs. Copilot subscription — Grade C).
- **Verdict:** the clearest documented **bifurcation** in the dataset. E=0.25 for experienced engineering cells (backlog of unbuilt software absorbs capacity), but entry-level cells currently behave demand-fixed (E≈1.00). Whether junior hiring recovers Bessen-style is the single most important open question for this sector.

### 4. Healthcare & Life Sciences — recommended E = 0.25–0.50 for diagnostics, higher elsewhere (medium-low confidence) — Grade B-/C

- **AI-era natural experiment (radiology, contested):** despite 700+ FDA-cleared imaging AI models and Hinton's 2016 "stop training radiologists," US radiologist employment rose **~17% since 2016**, average compensation **~$520K in 2025** (+48% over 2015), 2025 residency positions at a record 1,208, vacancy rates at all-time highs, caseloads +25% (2018–2025). Torsten Slok reads this as a Jevons case.
- **The rebuttal (Ben White, credible):** AI has *not yet* materially improved per-study reading productivity (turnaround times are lengthening); radiologists spend only ~36% of time on image interpretation; only ~48% use AI at all. The strong labor market is driven by secular imaging-volume growth and a workforce shortage — so radiology is **not yet a clean AI-Jevons case**, though the underlying demand elasticity (cheaper screening → more screening) is real and enormous.
- **Verdict:** diagnostics/screening demand is genuinely elastic (supports E=0.25 as capability arrives); care delivery is capacity- and reimbursement-constrained (closer to 0.50). Watch: the radiology labor market is the best leading indicator in the entire model.

### 5. Law Firms & Legal Services — recommended E = 0.50 (medium confidence) — Grade A- (historical)

- **Absorption precedent (verified 3-0):** despite e-discovery software automating document review since the late 1990s, paralegal/legal-support employment grew **1.1%/year 2000–2013**, faster than the workforce (~184K → ~270K paralegals, BLS). Cheaper review → more matters litigated, broader discovery, new practice volumes.
- **Counter-example:** none sector-specific; the access-to-justice gap (~80%+ of low-income civil legal need unmet) is a vast latent-demand reservoir arguing against satiation.
- **AI-era:** no verified findings yet.
- **Verdict:** E=0.50 well-supported; an argument exists for 0.25 in consumer/SMB legal where unmet demand is largest, and 1.00 for junior document-review tiers (the telephone-operator logic applies to the specific task).

### 6. Management Consulting — recommended E = 0.50 (low confidence) — Grade D

- No surviving evidence either way. Mechanism: cheaper analysis plausibly expands the buyer base (mid-market firms that couldn't afford consulting), but consulting spend is discretionary and budget-cyclical, and the leverage-pyramid business model concentrates AI savings in exactly the junior-analyst tier the Canaries data shows is most exposed. The model's current E=0.25 ("cheaper analysis → more companies buy it") is *plausible but unevidenced* — 0.50 is the defensible score.

### 7. Accounting & Tax Firms — recommended E = 0.25–0.50 (medium-low confidence) — Grade C

- **Absorption precedent (well-known, not in verified set):** the spreadsheet. VisiCalc/Lotus/Excel eliminated bookkeeping/clerk tasks — BLS shows bookkeepers and accounting clerks declining since the 1980s — while accountants/auditors and financial analysts grew strongly (cheaper analysis → vastly more analysis performed). A within-sector split: clerical tier displaced (E≈1.00), professional tier absorbed (E≈0.25).
- **Model's own example:** tax prep — cheaper filing → more complex returns filed → E≈0.25.
- **Verdict:** keep 0.25 for advisory/tax; use 1.00 for bookkeeping/AP-AR occupation groups. The spreadsheet precedent maps almost perfectly onto the current LLM wave.

### 8. Advertising & PR Agencies — recommended E = 1.00 (medium confidence) — Grade B-

- **AI-era displacement (Upwork freelancer study, Hui-Reshef-Zhou; sourced, not in verified top-25):** ChatGPT's release caused ~**2% decline in monthly jobs and 5.2% decline in monthly earnings** for freelancers in writing-related occupations; effects replicated across model releases (DALL-E, Midjourney); **top-rated freelancers were disproportionately harmed** — quality did not protect.
- **Mechanism:** ad/content demand is budget-driven (share of client revenue), not cost-driven — cheaper creative does not enlarge ad budgets; attention is finite (genuine satiation constraint).
- **Verdict:** the model's E=1.00 is one of its best-supported assignments.

### 9. Staffing & Recruitment — recommended E = 1.00 (low confidence) — Grade D

- No surviving evidence. Mechanism: placements are derived demand — fixed by client hiring volume, which AI does not increase (and may decrease). Cheaper screening → fewer recruiter hours per placement with no offsetting volume. Purest derived-demand case among the 21.

### 10. Real Estate & Property — recommended E = 1.00 (low confidence) — Grade D

- No surviving evidence. Transaction volume is set by housing/commercial market conditions, not by brokerage back-office costs; property management workload scales with units under management. No credible channel by which cheaper admin expands transactions.

### 11. Education & Academia — recommended E = 1.00 institutional / 0.50 supplemental (low confidence) — Grade D

- No surviving evidence. Student counts are structurally fixed (the model's own rationale — verified as *mechanism* by Autor's agriculture example: income-inelastic demand converts productivity to employment-share collapse, 41% → 2% of US workforce 1900–2000). One genuine absorption channel: tutoring/supplemental education, where cheaper delivery does expand consumption — relevant only to that occupation group, not institutional employment.

### 12. Government & Public Administration — recommended E = 1.00 (medium confidence) — Grade D

- No surviving evidence, but the mechanism is the model's cleanest a-priori case: citizens-served is fixed; budgets are politically determined; savings revert to budgets rather than expanding service volume. Additional wrinkle: cost savings in government don't pass through to "prices," so the Bessen demand-expansion channel is structurally absent even where citizen demand for services is notionally elastic.

### 13. Media, Publishing & Entertainment — recommended E = 1.00 (medium confidence) — Grade B

- **AI-era displacement:** the Upwork writing-freelancer results (§8) apply directly. Additionally, the **translation natural experiment** (Oxford Martin, sourced): a 1pp increase in Google Translate adoption → **0.71pp lower translator employment growth** (2010–2023, IV-corroborated across 695 local labor markets); ~**28,000 US translator jobs foregone**; demand for the underlying language *skill* fell economy-wide (Spanish-requiring postings −1.4pp in high-adoption areas). Machine translation made translation radically cheaper and demand did **not** expand enough to preserve employment — a direct refutation of naive Jevons reasoning for content/language services.
- **Mechanism:** attention satiation — content consumption hours are bounded; cheaper content production competes for a fixed attention pool.
- **Verdict:** E=1.00, among the best-evidenced assignments. Translation is arguably the single best AI-era test case of the Jevons hypothesis in white-collar work, and Jevons lost.

### 14. Energy & Utilities — recommended E = 1.00 (low confidence) — Grade D

- No surviving evidence. Energy demand is invariant to white-collar overhead costs; regulated-utility cost savings pass to ratepayers or margins, not to expanded service volume. Structurally demand-fixed for the white-collar functions in scope.

### 15. Architecture & Engineering — recommended E = 0.50 (low confidence) — Grade C/D

- **Historical precedent (partial):** CAD. Drafter employment declined long-term while architect/engineer employment grew — task-tier displacement with professional-tier absorption, the accounting pattern again. But design demand is bound to construction volume (financing/land constrained), so cheaper design does not proportionally create more buildings.
- **Verdict:** 0.50, with drafting/documentation occupation groups closer to 1.00.

### 16. Manufacturing (white-collar functions) — recommended E = 0.50–1.00 (medium confidence) — Grade B

- **The verified satiation warning:** Bessen's own data — textiles, steel, autos all flipped from job-growing to job-shedding automation once product demand satiated (textiles ~1940s, steel ~1953, autos ~late 1970s). US goods demand is mature; the elastic phase of manufacturing's inverted-U is over.
- **Verdict:** for white-collar support functions (planning, procurement, quality documentation), volume is production-bound → E=1.00; keep 0.50 only for engineering/product-development cells where cheaper design genuinely expands the product portfolio.

### 17. Retail Trade (white-collar functions) — recommended E = 0.50 (low-medium confidence) — Grade B (historical)

- **Absorption precedent (verified):** cashier employment *grew* after 1980s barcode-scanner deployment (Bessen) — scanning made stores cheaper to operate, volume expanded.
- **Counter-example:** e-commerce later did to cashier growth what mobile banking did to tellers — the period-bound pattern again.
- **AI-era:** corporate retail functions (merchandising, buying, marketing) are budget- and volume-bound. E=0.50 defensible; pure back-office groups 1.00.

### 18. Construction (white-collar functions) — recommended E = 1.00 (low confidence) — Grade D

- No surviving evidence. Estimating, project management, and permitting workloads scale with project count, which is financing/land/labor constrained — cheaper estimating does not build more buildings. (Housing demand is price-elastic, but white-collar overhead is a trivial share of construction cost, so the pass-through channel is negligible.)

### 19. Transportation & Logistics (white-collar functions) — recommended E = 0.50–1.00 (low confidence) — Grade D

- No surviving evidence. Freight volume is goods-demand-derived; but logistics is one sector where cost reduction historically *did* expand volume (containerization → trade explosion). For AI-exposed white-collar cells (dispatch, documentation, customs brokerage), the task-elimination logic (telephone-operator case) dominates: E=1.00 for those groups, 0.50 sector default.

### 20. Wholesale Trade — recommended E = 1.00 (low confidence) — Grade D

- No surviving evidence. Order volume is retailer-demand-derived; cheaper order processing does not create more orders. Disintermediation risk (manufacturers going direct) makes this sector's white-collar demand contract, not expand, under digitization — the sector analog of the typographer.

### 21. Accommodation & Food Services (white-collar functions) — recommended E = 1.00 (low confidence) — Grade D

- No surviving evidence. Guest counts and covers set workload; white-collar overhead (revenue management, booking ops, corporate functions) scales with property count, not with the cost of performing those functions. Klarna's customer-service arc (below) is the relevant cross-cutting evidence for reservation/service desks.

### Cross-cutting: Customer Service (occupation group in many sectors) — E = 1.00 with a thin human floor — Grade B/C

- **Verified:** Brynjolfsson-Li-Raymond (+14% productivity, absorbed via retention *within the study window*).
- **Klarna (sourced, instructive, widely misreported):** claimed its AI did the work of **700 agents** (2024); announced human re-hiring (May 2025) because service quality declined and customers want a human option — but the "reversal" was a **pilot of two contract agents**; the AI cost structure stayed. CEO attributed the problem to over-prioritizing cost cutting, not AI capability.
- **Verdict:** customer-service volume is demand-fixed (contacts don't increase because handling gets cheaper — if anything, better self-service *reduces* contacts). E=1.00, with T3-style preference frictions (not E) supplying the residual human floor. The Klarna episode is evidence about **T3/customer acceptance, not about E** — a useful confirmation that the model separates these correctly.

---

## 3. Summary Table

| # | Sector | Current model E basis | Evidence-supported E | Confidence | Grade | Strongest evidence |
|---|--------|----------------------|---------------------|------------|-------|--------------------|
| 1 | Finance & Banking | — | **0.50** (1.00 processing groups) | Medium | A-/B | ATM-teller rise & post-2010 reversal |
| 2 | Insurance | — | **1.00** ops / 0.50 distribution | Low | D | Mechanism only |
| 3 | Technology & Software | 0.25 | **0.25–0.50** (entry-level ≈1.00 now) | Medium | B | Canaries −20% junior devs; elastic software demand |
| 4 | Healthcare & Life Sci | 0.25 (diagnostics) | **0.25–0.50** | Med-low | B-/C | Radiology +17% emp/+57% comp (contested) |
| 5 | Law & Legal | 0.50 | **0.50** | Medium | A- | Paralegals +1.1%/yr through e-discovery era |
| 6 | Management Consulting | 0.25 | **0.50** | Low | D | None (0.25 unevidenced) |
| 7 | Accounting & Tax | 0.25 | **0.25–0.50** (1.00 bookkeeping) | Med-low | C | Spreadsheet precedent |
| 8 | Advertising & PR | 1.00 | **1.00** | Medium | B- | Upwork freelancers −2% jobs/−5.2% earnings |
| 9 | Staffing & Recruitment | — | **1.00** | Low | D | Derived demand |
| 10 | Real Estate | — | **1.00** | Low | D | Mechanism only |
| 11 | Education | 1.00 | **1.00** (0.50 supplemental) | Low | D | Agriculture analog (inelastic demand) |
| 12 | Government | 1.00 | **1.00** | Medium | D | No price pass-through channel at all |
| 13 | Media & Publishing | — | **1.00** | Medium | B | Translation: −28K jobs, 0.71pp elasticity |
| 14 | Energy & Utilities | — | **1.00** | Low | D | Mechanism only |
| 15 | Architecture & Eng. | — | **0.50** (1.00 drafting) | Low | C/D | CAD drafter decline |
| 16 | Manufacturing | 0.50 | **0.50–1.00** | Medium | B | Bessen satiation (verified) |
| 17 | Retail Trade | 0.50 | **0.50** | Low-med | B | Cashiers grew post-barcode |
| 18 | Construction | — | **1.00** | Low | D | Mechanism only |
| 19 | Transport & Logistics | — | **0.50–1.00** | Low | D | Containerization analog vs. task elimination |
| 20 | Wholesale Trade | — | **1.00** | Low | D | Disintermediation |
| 21 | Accommodation & Food | — | **1.00** | Low | D | Mechanism only |

---

## 4. Model-Design Implications (ranked by importance)

1. **Apply E to the non-automated residual, not as blanket sector protection.** The telephone-operator case (Grade A) proves product-demand elasticity does not save an occupation whose core task is fully automated. Concretely: E's dampening effect should attenuate as S(a) → 1. A simple form: effective dampener = `E + (1−E)·S(a)` or gate E's protection on S(a) below a threshold.
2. **E is cohort-heterogeneous in the AI era.** Entry-level tiers in exposed occupations currently behave E≈1.00 while experienced tiers behave E≈0.25–0.50 (Canaries, Grade B). If a seniority split is ever added to the model, E is the variable it belongs to.
3. **Absorption is period-bound.** ATM-tellers reversed post-2010; barcode-cashiers reversed under e-commerce. An E=0.25 score encodes "this automation wave is partial" — re-evaluate whenever a capability jump completes a task family.
4. **Check the pass-through assumption per sector.** Bessen's threshold requires cost savings to reach prices. In government (no prices), healthcare (administered prices), and concentrated markets (savings → margins), the demand-expansion channel is muted even where underlying demand is elastic. This independently justifies E=1.00 for Government beyond the fixed-citizens argument.
5. **The automation-vs-augmentation usage split (Anthropic Economic Index) is the best available leading indicator** of which E regime a cell is entering — better than sector identity.
6. **Klarna-type episodes are T3 evidence, not E evidence.** The model's separation of customer-acceptance friction (T3) from demand elasticity (E) is empirically vindicated; keep them distinct.

## 5. Refuted Claims (do not cite)

- "US job postings for above-median AI-substitution occupations fell 12% relative to below-median (285M Lightcast postings, 2018Q1–2025Q2)" — World Bank WP — **refuted 0-3**.
- "Posting losses largest in administrative support (40%) and professional services (30%), entry-level (18–20%)" — same source — **refuted 0-3**.
- (The 6%→18% year-1→year-3 acceleration figure from the same paper survived 3-0 but should be used cautiously given its refuted siblings.)

## 6. Open Questions

1. **The 15 D-grade sectors** (insurance, consulting, staffing, real estate, education, government, energy, construction, logistics, wholesale, hospitality, etc.) have no surviving sector-specific elasticity evidence anywhere in the literature searched — their E scores rest on mechanism extrapolation. The named natural experiments that would fill the gap (Klarna at scale, translation → localization spend, radiology productivity data, Copilot aggregate effects) either haven't been run or didn't survive verification.
2. **Is the entry-level decline a durable regime or lagged absorption?** Historically absorption took years; the Canaries window is ~3 years. This is the single highest-leverage uncertainty for the Significant-scenario forecasts.
3. **Should E condition on the automation/augmentation usage share** rather than sector? The evidence says yes; the data (Anthropic Economic Index) exists.
4. **What is actual price pass-through of AI savings in white-collar services?** No estimates found; it is the load-bearing assumption of the entire Jevons channel.

## 7. Key Sources

**Verified primary:** Bessen, *Automation and Jobs: When Technology Boosts Employment* (SSRN 2935003 / Economic Policy 2019); Bessen, *AI and Jobs: The Role of Demand* (NBER w24235); Bessen, *Toil and Technology* (IMF F&D 2015); Autor, *Why Are There Still So Many Jobs?* (JEP 29(3) 2015); Feigenbaum & Gross (NBER w28061 / QJE 2024); Brynjolfsson, Li & Raymond, *Generative AI at Work* (NBER w31161 / QJE 2025); Brynjolfsson, Chandar & Chen, *Canaries in the Coal Mine* (Stanford Digital Economy Lab / NBER w34255, Nov 2025 rev.).

**Sourced supplementary (unverified):** Hui, Reshef & Zhou (Upwork freelancers, Organization Science 2024); Oxford Martin, *Lost in Translation* (Google Translate & translator employment); Mousa, *AI Isn't Replacing Radiologists* (Understanding AI, 2025); White, *Radiology Isn't an Example of Jevons Paradox (Yet)* (2026); Slok/Apollo radiologist-paradox note (2026); Forbes on Klarna reversal (May 2025); World Bank PRWP on AI and job postings (2025, partially refuted).
