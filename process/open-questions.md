# Open Questions

Unresolved questions surfaced during development but not yet settled. These are the things worth revisiting when the project gets its next round of attention.

## Credit Mechanics

### Charitable credit calibration (25% credit, 3% liability cap)
Numbers are decided as the stake in the ground (per `decisions-log.md`). Calibration validation still open: no donor-behavior modeling has been done to test whether the 50%/5% pair optimally balances incentive strength against the zero-out-your-taxes abuse pattern. The numbers may need to move once empirical modeling exists.

### Charitable giving: RESOLVED on realization, OPEN on the deduction/credit side (updated Aug 2026)

**Resolved.** A donation of appreciated property is a **Rule 3 realization event** — a charity is a different tax owner. Both the June 2026 punt (status-quo non-realization + FMV deduction) and the older basis-only-deduction spec language are superseded; `technical_spec.md` v0.4 and the published essay now agree. The FMV-vs-basis question is moot on the capital-gains side: taxing the gain and allowing an FMV deduction produces a net subsidy of **rate x basis** — basis-alignment reached through the realization leg — and it phases in progressively via the sliding scale, so donors still inside the lifetime exemption keep current-law treatment in full.

**Still open — the deduction/credit interaction.** The FMV deduction assumes current income-tax architecture. Under the income tax proposal all deductions are eliminated and charitable giving becomes a **25% credit capped at 3% of liability**. Realization + capped credit collapses the federal share of a large gift to roughly 6%, versus 37% with an FMV deduction and 74% under current law — a materially different policy that has not been decided. Sequencing question the flagship does not answer: does its realization rule assume Phase 1 or Phase 2?

**Also still open (unchanged):** DAF and private-foundation payout/warehousing rules, which realization does not touch; and whether the 25%/3% credit calibration should move now that the gain is taxed separately.

### Medical credit calibration (30% refundable, $5K threshold)
Numbers are decided as the stake in the ground (per `decisions-log.md`). Open work distinct from the structural choice: should the threshold scale with income or household size? Should the percentage phase up for very large expenses (e.g., 30% below $50K, 50% above)? How does the credit interact with ACA subsidies, which remain in place?

## Receipt Tracking & Compliance Burden

### Charitable giving still requires receipt tracking
One of the pitches of the framework is drastic simplification for ordinary filers. But if the charitable credit exists, so does the receipt-tracking apparatus that makes charitable deductions annoying today. We haven't resolved how to keep the credit without recreating the paperwork.

### Medical receipts too
Same problem, larger scale. Medical receipts are messier than charitable (EOBs, HSAs, pharmacy receipts, dental, vision). If we retain a medical credit, we retain the substantiation problem. Is there a way to piggyback on existing insurer/provider reporting (1095 forms, etc.) to avoid pushing the burden onto filers?

## USA / Savings Account Overlap

*Resolved June 2026 — see `decisions-log.md`. The USA medical / Phase 2 medical credit double-dip is settled (no stacking; USA-paid dollars excluded from the credit base, mirroring current HSA rules). Remaining sub-issue — medical receipt substantiation mechanism — folded into the general "Receipt Tracking & Compliance Burden" item above.*

## Lifetime Gains Framework

### Gift tax as a separate tax type: keep or repeal?
The LGF essay treats gifts as cap-gains realization events (donor pays tax on unrealized gains at transfer). It also retains the $19K annual cash gift exclusion and eliminates the $13.6M lifetime gift exemption. What's not yet decided: should the gift tax remain a separate tax type at all, or does it collapse entirely once gifts are realization events? The simplification win is removing another layer of the code. The open question is whether anything in the gift tax (gift-splitting, generation-skipping rules, certain trust structures) does work that cap-gains realization alone doesn't.

### Gift valuation problem
Donor/recipient basis tension helps police valuation, but not perfectly. Artwork, private company shares, and illiquid real estate can be gifted at aggressive valuations. We decided to leave it alone for now, but this is the most likely attack vector once the framework is in place.

### Death valuation at scale
IRS qualified appraisal infrastructure exists but is thin. If death becomes the dominant realization event, appraisal demand will spike. Is the capacity there? Should the framework fund appraisal infrastructure?

### Does the lifetime counter follow marriage/divorce cleanly?
Each person has their own $2M exemption. What happens on marriage — do the counters merge? On divorce — do they split? On remarriage — reset, or cumulative?

*Partially resolved 2026-10-14:* death of a spouse is decided (spousal rollover + automatic portability; see `decisions-log.md`). Marriage, divorce, and the single-vs-two-counter architecture remain open (spec Section 3).

### Non-citizen surviving spouse (added 2026-10-14)
Spousal rollover defers tax to the survivor. If the survivor is not a U.S. citizen, she can leave before the deferred gain is ever collected. Current law handles this with a qualified domestic trust (QDOT) requirement for the marital deduction. Options: require a QDOT-style trust for rollover, or realize at the first death for non-citizen spouses. Tax-lawyer detail; spec-only, not essay.

### State sourcing: should LGF include a national rule pro-rating gains by years of state residency? (added 2026-11-01)
The published Prop 40 essay (`prop-40-canary.md`) pro-rates gains by residency at the state level: California taxes the share of a gain that accrued during California years, at any realization event (sale, borrowing, gift, death), in both directions. Its 2028 section calls for "one national rule for which state gets to tax a gain." `technical_spec.md` currently says the framework is federal and leaves state capital gains taxes unaffected (Section 0, item 5). Open: should LGF propose a federal sourcing rule (precedent: Congress set one for retirement income in 4 U.S.C. §114, 1996) or stay silent on states? Sub-questions: time-weighted vs. value-at-departure apportionment (time-weighting avoids valuation but misattributes lumpy late gains); holding-period records for pre-enactment assets; credits for tax paid to other states (*Wynne* internal-consistency test).

## Inheritance as Income (direction decided 2026-12-07; design open)

Direction is decided (see `decisions-log.md`, 2026-12-07). These design calls are not.

Terminology (decided 2026-12-08): the receipts ledger is the **Lifetime Inheritance Ledger**, parallel to and separate from the LGF gains ledger. See `decisions-log.md`.

### Exclusion level and unit
~$10M lifetime per recipient was the original stake. **Matt's lean (2026-12-08): $5M per recipient, indexed**, with the $19K per-donor annual exclusion repealed and replaced by a ~$20K/yr per-recipient de minimis from all sources (doesn't multiply), carve-outs for support of minors and direct tuition/medical payments, and an Ireland-style filing trigger at 80% of the exclusion. Not yet logged as decided. Open: $5M vs. $10M vs. $15M (lower reaches upper-middle wealth and strains Tenet 3); indexing (presumably in parallel with LGF); per-recipient (Batchelder) vs. per-donor-recipient pair. TPC scored Batchelder at $340B/decade at $2.5M; a $10M threshold is order of $10-20B/yr. Needs our own estimate.

### Rate: ordinary income only, or ordinary + payroll?
Batchelder adds payroll tax. Payroll ties to benefits, so including it is conceptually muddy. Lean (Claude's, not decided): ordinary income only.

### Do lifetime gifts count against the same ledger? (lean: yes, the Lifetime Inheritance Ledger; not the LGF ledger)
They have to, or the tax is avoided by giving early. Interacts with the open "gift tax as a separate tax type" question above: this may answer it (gifts above the $19K annual exclusion count as receipts to the recipient; the gift tax goes away).

### Trusts and generation-skipping
The make-or-break question. Options: tax at distribution to the beneficiary (simple, but trusts can warehouse indefinitely); tax at funding with deemed beneficiaries; an entity-level charge on undistributed trust assets every N years (UK-style 10-year charge). If none is workable, fallback is a slim estate tax with an LGF credit (option B in the decision). **Leading candidate (added 2026-12-07):** an annual withholding on large trust assets, creditable against the beneficiaries' eventual inheritance tax. Same mechanism as the Murray/Wyden Fair Trusts for Fiscal Responsibility Act (Apr 2026: 1% on $50-100M rising to 3% above $1B, refundable against estate tax) and Galle/Gamage/Lord, "Taxing Dynasties" (2026), which argues Batchelder-style reforms are insufficient without it. See `research.md`.

### Spouses, charities, and illiquid receipts
Spouse receipts presumably excluded (mirrors LGF spousal rollover). Charitable bequests excluded (no individual recipient). Illiquid inherited assets (private stock, a family business) create a cash-tax-on-non-cash-receipt problem: installment payments, as in LGF's illiquid-asset rule?

### Interaction with LGF at death and the USA
Order of operations: LGF tax on the decedent's final return first, heir taxed on the net amount received. Inherited USA balances (Roth-style 10-year drain): count at receipt or at drain?

## Revenue & Modeling

### Revenue range inconsistency ($75-230B in flagship vs. $85-200B in companion docs)
The flagship essay states $75-230B/year, midpoint ~$153B (was $45-170B / ~$108B before basis indexing was dropped on 2026-10-14). Internal docs and several drafts cite $85-200B. Per the source-of-truth rule, the flagship number wins; companion docs should be aligned. The range is also still too wide — needs tighter modeling with explicit scenarios (aggressive avoidance, moderate avoidance, full compliance).

### Interaction effects between components
We've modeled components largely in isolation. When you stack income tax rate table changes with deduction elimination with FICA reform with USA conversion, the interactions are non-trivial. No integrated model yet.

## USA Room Accrual

### Room accrual start: birth or age 18?
Room banking is decided (see decisions-log, July 2026); the accrual start date is not. From birth is consistent with the $1K seed and gifts-to-kids fundability, but lets well-off parents shelter $540K per child by 18 (partially blunted by the fact that capacity is equal for all kids and unused room banks for the poor kid's later use). Age 18 is Canada's rule and kills the optics problem, but then kid-directed gifts (Dell, Shotwell) need their own room source — a carve-out, which is its own smell. Related: new citizens/residents should accrue from arrival, not birth; define "arrival" (residency? citizenship? visa class?).

### Trump Account routing: where does it land, and is routed philanthropy charitable? (added 2026-12-08, parked)
Matt's position (consistent with the published Trump Accounts essay): the genuinely novel feature is efficient donor-to-child routing (Dell: $250 x ~25M kids by ZIP; Shotwell). Name and account design are broken and redundant with 529/Roth/brokerage; scrap everything but routing. **Open:** (1) *Where routing lands.* LGF and the Lifetime Inheritance Ledger are tax rules, not accounts; routing needs a destination, which in our plan is the USA (parked). Options: say publicly that routing waits for the USA (lean), or a standalone routing layer that deposits into whatever account the child has (fallback if Trump Accounts get real donor traction). (2) *Charitable or personal gift?* Candidate line: donor selects a class of children by rule (ZIP, income) = charitable (donor gets the charitable credit); donor selects named individuals = personal gift (receipt to the child, no credit). Child side is moot at small amounts (under the ~$20K per-recipient de minimis). Parent funding needs no account-specific rule: it is a receipt to the child under the de minimis and $5M ledger.

### Naming the receipts ledger: "Lifetime Inheritance Ledger" vs. "LIF" (added 2026-12-08)
Logged name is Lifetime Inheritance Ledger (acronym LIL, awkward). Matt has used "LIF." Pick one and apply across decisions-log, open-questions, research.

### Self-adjusting tax settings (added 2026-12-08, parked for "How Are We Keeping Score?")
Matt's idea: with a small set of named settings, some could adjust automatically against a rubric of outcome targets (deficit, GDP, median income, unemployment, birthrate). Precedent: bracket inflation indexing (1985), Social Security COLAs, the Fed's dual mandate (Congress sets goals, delegate turns the dial), Sweden's pension balancing mechanism, automatic stabilizers. Problems: multiple targets conflict (weights are the politics); weak causal link from tax settings to some targets (birthrate: drop it); a deficit target is procyclical unless cyclically adjusted; nondelegation risk (FCC v. Consumers' Research, 2025, upheld a tax-like delegation; verify); "robots set my taxes" attack. Lean (Claude's): start narrow, one target and one setting, e.g., a cyclically adjusted deficit target moving the top rate within a Congress-set band (+/-2 pts) with congressional override. One-sentence teaser only in the simplicity post.

## Social Security Interaction (for the FICA/SS essay)

### USA withdrawals are invisible to SS benefit taxation
Because USA withdrawals are tax-free, they don't enter provisional income, so USA retirees escape the existing income-based taxation of SS benefits that Traditional-401(k) retirees face today (mirrors current Roth treatment, but at much larger scale once the USA is the only account). Is that a feature (consistent post-tax design) or a quiet base erosion the FICA/SS essay must address? Note: means-testing SS against USA *balances* is decided-rejected (see decisions-log July 2026); this item is only about the income-side interaction.

## Employer Transition

### Match pass-through: how hard can the conversion rule be?
The USA essay commits to a one-time rule: employers offering a match at enactment must fold its dollar value into base pay. Open design work: what's the base ("dollar value" = trailing-year actual match paid? the formula's expected value?), how it applies to non-matched employees at matching firms, whether small employers get a glide path, and what enforcement looks like (payroll audit? attestation?). Beyond the one-time conversion, pass-through relies on wage visibility and labor-market competition; is that enough, or does the umbrella employer-benefits essay need a stronger mechanism for the later FICA/ESNC transition?

### Interim payroll-tax treatment if USA ships before FICA reform
Converted match dollars paid as wages bear ~15.3% combined FICA that match dollars escape today (~$490/yr on a typical $3,200 match; roughly $9-10B/yr economy-wide). Current lean (July 2026): accept it and say so in the essay — it's small, honest, and Social Security-solvency-positive, and the match's FICA exemption was a loophole. Rejected for now: a sunsetting FICA exclusion for payroll-routed USA deposits (invites relabeling wages as "contributions" — an 8% ESNC dodge worth ~$2,400/employee/yr at the $30K cap once ESNC exists); making FICA reform a prerequisite (breaks modularity). Revisit if employer-side politics demand a sweetener.

## Structural

### Corporate tax scope-out is convenient but unstable
We've scoped out corporate taxation, but the line between personal and corporate income is exactly where the ultra-wealthy play (pass-throughs, closely-held C-corps, holding companies). Is the scope-out defensible long-term, or a known weakness?

## Legacy Open Questions

*Merged from an older `OpenQuestions.md` brainstorm doc. Some of these may have been resolved since; flagged here so they don't get lost.*

### K-1 income treatment
Pass-through income via K-1s is where a lot of the ultra-wealthy actually get paid. How does the framework handle K-1 distributions vs. the Phase 2 Market Compensation Requirement?

### International tax interaction
US citizens abroad, foreign investors in US assets, treaty implications. Not addressed anywhere in the current framework.

### Philosophy clarity
Is the underlying philosophy (simplicity > targeted fairness, systems > patches, closing exits > raising rates) communicated clearly enough in the current essays, or is it getting lost in the mechanics?

### If death triggers realization, are we effectively keeping the estate tax by another name?
Somewhat yes — but the framing matters. Estate tax is a separate tax type with its own threshold, rules, and workarounds. Death-as-realization is the same rule applied to every life event. Worth making this contrast explicit in the essays.

### VC / Silicon Valley objection: "don't punish repeat success"
The likely pushback from VCs and serial founders is: "why should my prior success raise my rates? You're punishing the people who start multiple companies." Response elements worth developing:
- Existing wealth is a massive de-risker; starting a company when you already have $50M is structurally safer than starting one with $50K in savings.
- Empirical claim worth checking: founders who are already wealthy don't pull back from starting new companies at the margin when tax rates rise.
- Luck is a much bigger factor in outlier success than the VC narrative admits (there's data on this — worth citing).
- Even at phased-up rates, successful entrepreneurs still make a lot of money. The framework caps the rate of compounding advantage, not the upside.

### Payment flexibility for illiquid assets — section placement
Should the "payment flexibility for illiquid assets" FAQ move into the Practical Concerns section, next to the related FAQ? Currently separated.

### Rule 3 borrowing: measurement rule — collateral-gain vs. gain-equal-to-loan (added 2026-07-23)
The published spec deems the full unrealized gain on *pledged collateral* realized at borrowing. The Gallego ROBINHOOD Act (S.4662) and Ackman's 2024 proposal instead recognize gain equal to the *loan amount*, with taxpayer-elective lot identification and basis step-up. **The tension:** the collateral rule can tax more than the borrower received (at 30% LTV, a $30M loan against a $10M-basis/$100M pledge triggers ~$22.5M tax — 75% of proceeds), and the "pledged collateral" set is lender-driven and contested (blanket liens, margin accounts, substitutions, revolver draws). The loan-amount rule has a clean invariant (tax ≤ rate × proceeds, always payable from the loan) and replaces collateral disputes with existing specific-lot-ID machinery — but needs a default ordering rule (Yale Budget Lab used FIFO; the respectable anti-electivity argument) and a high-water-mark rule so refinancings aren't re-taxed (a flaw in ROBINHOOD's text). **What's at stake:** simplicity, liquidity-fairness, and consistency with the anti-deferral purpose (with death closed, the collateral rule's extra harshness buys little). Candidate answers: keep collateral rule; switch to gain-equal-to-loan + lot-ID + HWM + FIFO default; hybrid. Changes published technical_spec + LGF essay if switched. Needs modeling before deciding. Context: `process/research.md` ROBINHOOD sections.

### Rule 3 borrowing: primary residences and exemption-burning (added 2026-07-23)
Under a universal borrowing rule, ordinary transactions consume lifetime exemption room: a $200K cash-out refi on an appreciated home = $200K of deemed gain at 0% tax but −10% of a $2M lifetime exemption. Politically demagoguable ("the government tracks your mortgage") and distributionally real for long-tenure homeowners in appreciated markets. Note the published spec already zeroes purchase-money mortgages (no gain in collateral), so this bites only equity extraction from appreciated homes. **Candidate answers:** a §121-style primary-residence carve-out for borrowing only (sales/death still count); a de minimis annual borrowing floor; or a principled defense that room-burning is correct (equity extraction *is* consumption of unrealized gains) paired with the observation that the $2M exemption absorbs typical homeowner extraction many times over. Interacts with the measurement-rule question above (loan-amount measurement shrinks the burn). Needs distributional back-of-envelope before deciding.

## Folded in from the Oct 2026 Claude project merge

*Policy questions that lived only in the old chat project. Added 2026-10-12.*

### Small-business lifetime capital gains exemption (shops, restaurants)
Matt has considered a dedicated lifetime exemption for small shop/restaurant owners alongside killing §1031 and stepped-up basis. **Tension:** LGF already gives everyone a $2M ($4M MFJ) lifetime exemption, and the "redundant windfall" argument used against QSBS cuts equally against a second carve-out here. Lean (Claude's, not decided): out, unless a worked example shows a typical owner's exit gain materially exceeds the $2M/$4M exemption.

### Pair savings reform with Social Security restructuring?
Should the USA be paired with unbundling disability (SSDI) from retirement in Social Security? Research stage. Related: the USA-withdrawals-vs-SS-benefit-taxation item above.

### Health care: ESI exclusion / HSA consolidation
Healthcare is formally out of scope (decisions-log), but the USA already absorbs HSAs and §213(d) medical withdrawals. Research in progress on the ~$300B/yr ESI exclusion; no position written. Connects to the "deconstruct employer benefits" idea.

### VAT as a corporate tax replacement
Explored, not decided. Corporate tax is out of scope (decisions-log); this is the natural content of the "corporate tax from the left" / corporate scope-out companion essays.

### Storefront vacancy pricing
An externality-based local vacancy charge (tested against Jamaica Plain Centre/South St vacancies). Complementary local measure or out of scope? Scope discipline says out: it's municipal, not federal.
