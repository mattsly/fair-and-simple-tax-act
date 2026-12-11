## ROBINHOOD Act — loan-as-realization in Congress (added 2026-07-23)

Two bills, same brand, different architecture. Together they show Congress converging on LGF Rule 3's borrowing trigger. Nowhere in the repo until now; this is the strongest external validation of the loan-as-realization design to date.

### Goldman version (House, Dec 2025)
[Press release](https://goldman.house.gov/media/press-releases/rep-dan-goldman-introduces-new-tax-wealthiest-americans-generating-estimated). A 20% **excise tax on the loan itself** — not a realization rule.

- Applies to individuals with income over $400K ($450K joint).
- No basis adjustment → double taxation: 20% on the loan now, full capital gains on the same appreciation at eventual sale.
- Carve-outs gut it: home mortgages, HELOCs, **margin loans** (the closest substitute for the SBLOCs it targets), farmland credit.
- Revenue claim: $276B/10yr, from $138B outstanding securities-backed loans ([Fed estimate, Q1 2024](https://www.federalreserve.gov/econres/notes/feds-notes/estimating-securities-based-loans-outstanding-20240802.html)). Math is mushy — $138B × 20% = $27.6B once.
- Attacked from the right as a wealth tax (S-Corp Assn, "Wealth Tax Mania Spreads East," Dec 2025) despite the $400K threshold and excise design.

### Gallego version (Senate, May 2026)
[Full text (PDF)](https://www.gallego.senate.gov/wp-content/uploads/2026/05/260528-ROBINHOOD-Act_Final-Text.pdf) · [press release](https://www.gallego.senate.gov/news/press-releases/gallego-introduces-legislation-to-crack-down-on-billionaire-tax-loophole/). Fixed the architecture and narrowed the target:

- **Deemed realization, gain-equal-to-loan:** taxpayer *identifies* long-term lots whose combined gain ≥ loan amount; those lots deemed sold at FMV (§1299(a)). Basis steps up to FMV on identified lots (§1299(b)). Elective lot-ID = no collateral disputes, no LTV fights.
- Note it's gain = loan amount, not proceeds = loan — slightly harsher than a real sale ($1M loan on 90%-gain stock recognizes $1M, vs $900K on an actual $1M sale).
- **Applicable taxpayer:** income >$100M OR assets >$1B, met **each of 3 preceding years**; sticky status (exit requires 3 years below *half* thresholds + election). Trusts at $10M/$100M. Entity look-through with §318 constructive ownership. Expat 10-year tail.
- **Existing loans swept in:** outstanding balances deemed a single new loan on Jan 1, 2027 — retroactive teeth for existing buy-borrow-die stacks.
- Leases >5 years treated as loans (anti-avoidance).
- Nontradable valuation floor includes "value used to secure indebtedness" (§1299B(d)(2)(E)) — the same LTV-floor logic as our technical_spec, independently arrived at.
- Warts: no capital-loss offset against deemed gains (punitive, asymmetric); no basis step-up for depreciable property (double-tax landmine for real estate); "any loan issued" appears to re-tax refinancings (no netting / high-water-mark rule).

### Analysis vs. LGF

- **The complexity lives in the cliff:** ~22 of the bill's 29 pages (Secs. 1299A/1299B — lookbacks, sticky status, divorce/expat/trust rules, six-way "greatest of" valuation) exist solely to define *who's covered*. The mechanism fits in ~7. An exemption parameter deletes the 22.
- **Lifetime-counter gate has a circularity problem:** a gate keyed to past *realized* gains never triggers for the disciplined never-seller — the gated activity (borrowing) is what would fill the counter. Fix = count loan-deemed gains for everyone, tax only above the exemption… which is no longer a coverage test, it's the LGF. One-sentence pitch to Gallego/Goldman staff: *don't define who's covered, define what's exempt.*
- **Evolution arc (essay frame):** excise on debt → realization of gain → (next) exemption instead of class test. "This bill is two revisions away from the Lifetime Gains Framework." Generous framing matters if the audience includes their staff.
- **Measurement rule — candidate LGF spec change (needs open-questions.md entry):** gain-equal-to-loan with taxpayer lot-ID may beat our collateral-gain rule. At 30% LTV, $30M loan / $10M-basis $100M pledge: collateral rule taxes $22.5M (75% of proceeds); loan rule taxes $7.5M (25%). Loan rule invariant: tax ≤ rate × proceeds, always payable from the loan. Also kills blanket-lien/margin/substitution ambiguity. Needs: default ordering rule + high-water-mark rule for serial borrowing. Since death is closed under LGF, the collateral rule's extra harshness buys nothing.
- **Second open question (needs open-questions.md entry):** under a universal rule, ordinary transactions burn exemption room (a $200K cash-out refi on an appreciated home = $200K of deemed gain at 0% but −10% of lifetime room). Demagoguable ("government tracks your mortgage"). Need a §121-style answer for primary residences or a principled defense of room-burning.
- **Counter transition:** counter starts at zero at enactment (reconstructing lifetime history is a nonstarter) → everyone's first $2M post-enactment is free, including billionaires'. Say it before critics do.

### Ackman convergence (added 2026-07-23)

Bill Ackman proposed the identical mechanism in [Aug 2024](https://x.com/BillAckman/status/1826361874654658880): loans in excess of basis "taxable as if you sold a like amount of stock" — proceeds-based loan-as-realization, same design as Gallego's bill. He simultaneously [opposes wealth taxes as expropriation](https://x.com/BillAckman/status/2005710812359622840) (Dec 2025, re California Prop 40). Nobody has connected Ackman's proposal to the ROBINHOOD Act. **Essay hook: "the billionaire and the senator agree on how to tax billionaires — they just don't know it yet."** Strongest available proof of the centrist lane: loan-as-realization is the fix both sides reach when they reject the other's frame.

### Why ROBINHOOD got no press (attention-economics note)

0%-odds minority bill = no stakes, no coverage. Too moderate to rally the left (concedes no wealth tax), auto-filed as "wealth tax mania" by the right. Name is SEO-poisoned by the brokerage. Sponsor distracted (DOJ campaign-spending probe, July 2026 NY Post scandal coverage, competitive midterm). Implication: the explainer/reference-piece lane for loan-as-realization is empty — being early beats being loud.

### Pundit/editorial response — the premise fight (added 2026-07-23)

The serious response to ROBINHOOD attacked the *premise*, not the bill:

- **[WaPo opinion, 2026-06-05](https://www.washingtonpost.com/opinions/2026/06/05/ruben-gallego-tax-plan-is-premised-myth-buy-borrow-die/):** "Gallego's tax plan is premised on the myth of 'buy, borrow, die'."
- **[Fox & Liscow at TPC, 2026-06-15](https://taxpolicycenter.org/taxvox/richs-real-tax-trick-isnt-buy-borrow-die):** top-1% borrowing ≈ **1-2% of economic income**; unrealized gains **20-40x larger**. Coinage: **"buy, save, die"** — the dominant shelter is untaxed compounding + step-up, not loans. Only ~60% of top-1% economic income (incl. unrealized gains) is in the current tax base (~71% inflation-adjusted). They say the Gallego/Goldman bill was "informed by our analysis." Their prescription: raise rates on the existing base + reform step-up.
- **[AAF, Dec 2025](https://www.americanactionforum.org/daily-dish/robin-hood-delivers-xmas-coal/):** regulatory boondoggle, behavioral adaptation. Plus S-Corp Assn "wealth tax mania." Punchbowl covered the introduction.

**LGF implication — the counter-punch essay:** the "myth" critique kills a standalone loan bill but argues *for* the systemic framework. If the big money is buy-SAVE-die (compounding + step-up), the fix is death-as-realization — LGF Rule 3, exactly what ROBINHOOD omits. Frame: "The Post is right that buy-borrow-die is a sideshow. The main event is buy-save-die, and only closing the death exit touches it." Agree with critics, out-flank the bill.

**[Yale Budget Lab modeling, Mar 2025](https://budgetlab.yale.edu/research/buy-borrow-die-options-reforming-tax-treatment-borrowing-against-appreciated-assets):** three loan-side options — deemed realization ($102B/10yr), 10% withholding ($147B), 0.5% excise on balances ($130B). Key details: their deemed-realization variant is *universal* (no wealth test) with a $250K/person/yr exemption and **FIFO lot ordering** (vs. Gallego's taxpayer-elective ID — FIFO is the respectable anti-electivity argument for the measurement-rule open question). Their annual-vs-lifetime exemption discussion names the tradeoff: lifetime kills debt-smoothing avoidance but requires cumulative tracking (= the LGF counter). Critically: **all three options leave step-up intact**, so borrowing stays tax-advantaged when returns exceed borrowing costs — loan-side patches can't reach the main shelter. Current-law tax advantage of borrowing vs. selling: ~12pp.

**Outreach implications:**
- **Fox (Michigan) & Liscow (Yale Law)** are the intellectual center of the debate; technical_spec already cites their 2024 paper; backlog already has a comparison piece. High-value academic outreach: LGF is the systemic answer to the limitation they keep flagging.
- **Ray Madoff's book "The Second Estate"** is the cultural engine of buy-borrow-die discourse ([Ezra Klein interview, 2026-04-17](https://www.nytimes.com/2026/04/17/opinion/ezra-klein-podcast-ray-madoff.html)). Existing contact; backlog's "read Madoff book" item now urgent.

### WaPo "myth" piece — full read (added 2026-07-23)

[WaPo Opinions, 2026-06-05](https://www.washingtonpost.com/opinions/2026/06/05/ruben-gallego-tax-plan-is-premised-myth-buy-borrow-die/) (Matt has gift link; byline/board status unverified). Claims and data:

- Cites [Fox & Liscow (Michigan/Yale)](https://repository.law.umich.edu/cgi/viewcontent.cgi?article=1397&context=law_econ_current): top-1% new borrowing ≈ 2% of economic income (incl. unrealized gains); their liquid income exceeds consumption; median top-1% household has 56% of economic income subject to income tax and **median debt/wealth = 0%**.
- Argument: strategy is rare → bill is "policy untethered from reality"; US income tax already very progressive; top-1% revenue share rising.
- Uses home-equity analogy (borrowing doesn't avoid tax for wage earners).

Observed omissions/weaknesses (facts, not framing):

- Never addresses stepped-up basis, though its own ¶2 describes it; Fox & Liscow's [TPC piece (6/15)](https://taxpolicycenter.org/taxvox/richs-real-tax-trick-isnt-buy-borrow-die) calls step-up "indefensible" and recommends reforming it — the op-ed cites the debunking half of its source and omits the prescription half.
- Median statistics can't detect a top-400 tail behavior; aggregate top-1% borrowing >$1T (Yale) and Musk's $94B pledge coexist with median debt/wealth = 0%.
- "56% subject to tax" ⇒ 44% of median top-1% economic income outside the tax base (worse at the tail: ProPublica 3.4% top-25 effective rate).
- Home-equity analogy assumes already-taxed wages — inapplicable to zero-salary low-basis founders.
- Context: post-2025 WaPo opinion-section mandate shift; keep provenance separate from substance in any response.

### Fox & Liscow key fact sheet (added 2026-07-23)

[Yale fact sheet, Jan 2025](https://economics.yale.edu/sites/default/files/publication-documents/2025-01/UnrealizedGainsandTaxesKeyFactSheet.pdf), summarizing ["The Role of Unrealized Gains and Borrowing in the Taxation of the Rich"](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5104644):

- **Share of economic income (incl. unrealized gains) captured by current tax base, by wealth percentile: 90-99th = 75%; 99.0-99.9th = 67%; top 0.1% = 50.2%.** Top 1% overall ≈ 60% (70% inflation-adjusted). The leak worsens as wealth rises — the gradient, not the average, is the LGF-relevant fact.
- **Tail outlier stat (their own):** Musk + Bezos + Buffett, 2014-2018: $137B asset growth vs. $5.7B tax-recognized income = **4%**.
- Top-1% borrowing = 1-2% of economic income; 50-90th percentiles borrowed a *higher share* of their unrealized gains (~2x) than the top 1% — borrowing against gains is more middle-class than billionaire behavior.
- Methodology note: they estimate *actual* unrealized gains per group (not assumed standard returns) — the credibility edge over prior economic-income studies.
- Their policy conclusion: raise ordinary + cap-gains rates on the existing base. (Tension to note: higher realization-based rates raise the value of deferral + step-up, strengthening buy-save-die unless the death exit is closed — rates and realization rules are complements.)

Reading path for reactions: Heath, [NYU L. Rev. note](https://www.nyulawreview.org/wp-content/uploads/2024/05/99-NYU-L-Rev-717.pdf) (taxing the borrow leg); Chamberlain, ["Borrowing as Realization,"](https://digitalcommons.law.buffalo.edu/buffalolawreview/vol73/iss2/6/) Buffalo L. Rev. (academic case for the mechanism); plus WaPo 6/5 and TPC 6/15 entries above.

### Fox & Liscow full paper — key stats (added 2026-07-23)

Read from `internal/fox-liscow.pdf` (Michigan Law & Econ WP 286, Jan 2025). Data: SCF 2004-2022 (oversamples rich; 256 households >$62M in 2022 wave) + Forbes 400 bolted on separately. Wealth cutoffs 2022: top 1% = $14M; top 0.1% = $62M.

- **Tax-base capture gradient (share of economic income in AGI, 2004-22 avg):** bottom 50% = 98%; 50-90th = 87%; 90-99th = 75%; 99-99.9th = 67%; top 0.1% ex-Forbes = 50.2%; **Forbes 400 = 48.1%**.
- **Average tax rate on economic income INVERTS at the top:** rises to 15.8% (99-99.9th), then falls — 12.1% (top 0.1%), **9.6% (Forbes 400) vs. 8.6% (50-90th percentiles)**. The 400 richest pay ≈ upper-middle-class average rates. Matches Yagan (2023) independently. [Chart candidate for Two Kinds of Rich / Buy Save Die.]
- **Composition, top 0.1%:** realized + unrealized gains = 73% of economic income; salary only 6%. Only ~27% of top-0.1% income is rate-hike-inelastic AGI types.
- **Borrowing detail:** top-1% debt stock $1.02T (66% is mortgages; 12% margin); new borrowing $62B/yr ≈ 2% of economic income (0.1%: 1.0%; 99-99.9: 2.4%). Forcing all borrowing into sales would raise top average rates only ~0.2pp. Forbes 400 borrowing not in SCF; F&L 2024 estimate ~$100B existing stock, new borrowing <2% of economic income.
- **Bimodal distribution rescues BBD from "myth":** 55% of top 1% borrow <0.1% of wealth, but **~15% borrow >5% of wealth, and that subgroup's borrowing ≈ 68% of its unrealized gains** (Appendix Fig 6 — verify against table before citing). Honest framing: not the dominant class strategy; a meaningful minority runs it hard. LGF loan rule = integrity valve, not revenue engine.
- **Unrealized-gain reservoirs (2022):** 90-99.9th ≈ $35T; top 1% ≈ $23T; top 0.1% ≈ $13.7T. Death exit reaches these; borrowing taxes reach ~$62B/yr of flow.
- Alternative capture measures: inflation-adjusted 71%; step-up/deferral-adjusted 59%; both 70%.

### Stats worth citing

- Next-richest 1% (beyond top 400) borrowed **>$1T in 2022 alone** ([Yale, role of unrealized gains and borrowing](https://economics.yale.edu/research/role-unrealized-gains-and-borrowing-taxation-rich)) — best single number for sizing buy-borrow-die.
- Musk had pledged **$94B** of Tesla shares as loan collateral as of 2022 (Forbes).
- ProPublica 2021: top-25 average effective rate **3.4%** (Musk 3.3%, Bezos 1%, Buffett 0.1%).
- $138B outstanding securities-backed loans (Fed, Q1 2024).

---

A few strong data points to consider adding:

**Tax Compliance Confidence:**
- IRS data shows ~40% of filers use professional tax prep services (H&R Block, tax attorneys, CPAs)
- Survey data: Only ~30% of Americans say they "fully understand" their tax obligations
- Gallup/AARP polls show majority of Americans find tax code "too complicated"

**Time Burden:**
- IRS estimates 7.1 billion hours annually on tax compliance (you cite this)
- That's roughly 21 hours per household per year
- Adds up to ~$213B in economic value lost to compliance alone

**Tax Gap:**
- IRS reports $600B+ annual "tax gap" (taxes owed but uncollected)
- Higher on capital gains and business income due to complexity
- Simplification directly improves collection rates

**Error Rates:**
- IRS audit data shows higher error rates on itemized deductions and complex credits
- EITC error rate ~24% (overpayment or underpayment)
- Simplification reduces these administrative errors

**Key Sources to Cite:**
- IRS Data Book (annual, public)
- Federal Reserve Survey of Consumer Finances
- Brookings Institution reports on tax compliance
- Tax Foundation studies on compliance burden

I'd recommend adding a sentence or two around **line 3-4** of the press release noting: *"[X]% of Americans lack confidence in their tax filing, and the average household spends 21 hours annually on compliance."* This sets emotional stakes before launching into policy.


---

### Q19 passthrough draft (15% annual capital return) — condensed summary

* Proposed a 15% annual capital-return allowance (up to 10 years) on documented owner capital; excess profit taxed as ordinary income; capital-return amounts counted against the $1.5M lifetime exemption; capital gains at exit still available.
* Goal: end S-corp wage/distribution arbitrage, curb carried-interest treatment, and reward documented risk-taking; S-corp vs LLC choice becomes tax-neutral.
* Examples showed ~31% effective rates on $500K profit with $200K invested; modest revenue gain from closing arbitrage (~$15–25B net after allowing the preference).
* Mechanics: salary optimization becomes irrelevant; allowance expires after 10 years; “use it or lose it” each year; lifetime exemption brake limits double-dipping.

### Why we didn’t adopt the 15% capital-return approach

* **Complexity vs. simplicity goal:** Annual capital-base tracking, documentation tests, and 10-year timers add moving parts; harder to message than a salary floor plus a single residual allowance percentage.
* **Audit/gaming risk:** Fair-market-value disputes on contributed property; timing games on capital infusions; pressure to inflate basis to grow the 15% benefit.
* **Uneven by business type:** Capital-heavy firms benefit more than sweat-heavy firms; we want a uniform rule for founders, professionals, and small services.
* **Overlap with lifetime exemption:** Annual capital-return amounts already consume the exemption, but still invite double counting debates and recordkeeping friction.
* **Fiscal uncertainty:** Revenue swing depends on capital-basis assertions; harder to bound than a flat residual percentage with a salary floor.
* **Cleaner alternative chosen:** The $120K compensation floor + 20% residual sweat-equity allowance (counting against the lifetime exemption) gives parity or better outcomes with fewer calculations and clearer guardrails.






Phases:

> **⚠️ SUPERSEDED (noted 2026-07-23).** The numbers in this phases sketch predate
> the published spec and are wrong on several points: exemption is **$2M/$4M MFJ**
> (not $1.5M); the rate **slides 0% → top ordinary rate (pegged, currently 37%),
> fully phased at $6M/$12M MFJ** (not a 0/15/20/27/32 ladder). Published
> `lifetime-gains-essay.md` + `technical_spec.md` are the source of truth.
> Kept for historical reference only.

PHASE 1: "The Billionaire Loophole Closure Act" (2025-2026)
What's in it:

Buy-borrow-die closure (asset-backed borrowing triggers deemed realization)
Simplified income tax brackets (6 brackets: 4%, 12%, 23%, 36%, 39%, 45%)
Stepped-up basis elimination (phased: $50M+ estates first 3 years, $20M+ next 3 years, then universal)
AMT/NIIT elimination + progressive lifetime capital gains rates (0% → 15% → 20% → 27% → 32%)
$1.5M lifetime capital gains exemption (replaces $500K home exclusion with universal exemption)
Pass-through & Carrieed Interest reform: $120K salary minimum + 50% of profits above salary at cap gains (counts toward exemption) + 50% ordinary income with SE tax
Universal $6,000/child benefit (consolidates CTC, EITC, childcare credits)

Revenue: $150-250B annually (when fully phased)
Political sell: "Close loopholes that only benefit ultra-wealthy, simplify taxes for everyone else by eliminating AMT/NIIT, and give every American a $1.5M lifetime exemption for building wealth."
Feasibility: HIGH - Pure loophole closure + simplification sweetener

PHASE 2: "The Social Security Solvency Act" (2027-2028)
What's in it:

Eliminate Social Security wage cap (6.2% on all wages, no ceiling)
Reduce self-employment tax 15.3% → 12%
Minor benefit reforms (means-test top 5%, raise retirement age 2 months for those under 50)

Revenue: $150-200B annually
Political sell: "Social Security trust fund depletes in 2033. This fixes it for 75+ years without cutting benefits for 95% of Americans. High earners finally contribute on all income. Small business owners get a tax cut."
Feasibility: MEDIUM-HIGH - Crisis creates urgency as 2033 approaches

PHASE 3: "The Universal Savings & Family Security Act" (2029-2030)
What's in it:
American Savings Account (ASA) - one account replaces 15+ types
Optional 12% conversion from legacy 401(k)/IRA (10-year window)

Revenue/Cost: Roughly neutral ($50-100B net cost)

USA conversion redesigned (June 2026): deprecation-first + optional PV-neutral conversion; pulls revenue forward (near-term debt paydown) but not a net raiser. Old "$1.2-1.3T one-time windfall" claim retired.

Political sell: "One retirement account instead of 15. One child benefit instead of three. Six simple brackets. Optional conversion at bargain 12% rate. This is what simplification actually looks like."
Feasibility: MEDIUM - Easier after Phases 1-2 build trust

PHASE 4: "The Final Simplification" (2031+)
What's in it:

Eliminate mortgage interest deduction (standard deduction already higher)
SALT → universal 10% credit (automatic, capped at $10K)
Charitable deduction → 30% universal credit (capped at 25% of tax liability)
Student loan interest, energy credits, home office → direct programs (outside tax code)

Revenue: $100-150B annually
Political sell: "No more hidden subsidies. Same treatment for everyone. If government wants to subsidize something, do it openly through direct programs - not buried in tax forms."
Feasibility: LOW-MEDIUM - Hardest phase, only works after 1-3 succeed

Why This Sequencing:

Phase 1 = Easy win (villains are billionaires, benefits are universal)
Phase 2 = Crisis-driven (SS depletion focuses minds)
Phase 3 = Rewards for trust (tangible benefits after proving you can execute)
Phase 4 = Cleanup (final distortions, only possible if 1-3 worked)

Total when fully implemented: $400-600B in annual deficit reduction




### Old Index PAge


The Tax Refactor is a proposal to "refactor" U.S. fiscal policy.

### Why This Matters
The U.S. tax system raises revenue in ways that are opaque, uneven, and increasingly disconnected from how Americans actually earn money and build wealth. It punishes work more reliably than wealth, rewards financial engineering over productive activity, and requires an entire parallel industry just to navigate it. The result is a system that is widely resented, poorly understood, and politically brittle.

At the same time, we are heading into a decade defined by two unavoidable realities:
1. An aging population that will put sustained pressure on Social Security and Medicare
2. A labor market that looks nothing like the one the tax code was designed for

Layering new credits on top of old deductions, or carving out yet another exception, only deepens the problem. Complexity itself has become a form of unfairness.

This proposal starts from a different premise:

If the tax code were simple, durable, and legible to ordinary citizens, many downstream problems would become easier to solve.

The policy design is based on three fundamental tenets (see below). These tenets will be referenced throughout, and are included in each independant proposal.

Phase 1 modernizes how we tax income and capital so that work, saving, and entrepreneurship are treated consistently and transparently.

Phase 2 strengthens Social Security by broadening its funding base in a way that reflects today’s economy, without cutting benefits for typical workers.

The goal is not to “win” a partisan argument or to optimize for a single constituency. It’s to build a tax system that can plausibly last: one that people can understand, comply with, and debate honestly.

A tax system that no one trusts cannot sustain a democratic society for long. This is an attempt to rebuild that trust, starting with the fundamentals.

### Why I'm Doing This

I’ve paid taxes as a student, a teacher, a W-2 employee, a startup employee, a founder, an executive, and an investor. I’ve filed as single and married, with and without kids. I’ve done my taxes by hand, used consumer software, hired professionals, filed extensions, and dealt with edge cases that only show up once you’ve lived in the system for a long time. None of this makes me special, but it does give me a wide, practical view of how the tax code actually behaves in the real world.

What stands out is not that taxes are too high or too low. It’s that the system is far more complex than it needs to be, in ways that actively distort behavior and undermine trust.

I’m a systems thinker by training and by instinct. I’ve spent my career designing and maintaining software systems, and one lesson carries across domains: complexity is not neutral. Every extra rule, exception, and workaround increases failure modes, shifts power to intermediaries, and makes honest reasoning harder. When a system becomes too complex to explain clearly, it stops being governable. The tax code now feels like a software system that has never been refactored, only patched.

I’m also an experienced product leader. Whether we like it or not, we are all customers of our government, and the tax code is how most of us interact with it most directly. For many households, taxes are the single largest “purchase” they make each year. Yet the experience is opaque, stressful, and often dependent on professional help. In any other domain, we would call that a design failure. A well-designed tax system should feel more like a simple checkout flow than a legal obstacle course. That means thinking explicitly about different user personas, defaults, automation, and clarity, not just statutory intent.

I sold a company a few years ago and now have time to work on problems that sit at the intersection of systems, numbers, and fairness. This is exactly that kind of problem. I’m not approaching it as an academic exercise or a campaign platform, but as a design challenge: how do we build a tax system that is simpler, more legible, and more durable over time?

Finally, I’m doing this as an American citizen and a parent. I’m concerned about the long-term fiscal health of the country my kids will inherit, and about a political environment that makes sensible reform feel impossible. I believe we need to find a middle ground that protects and rewards innovation and work, while also acknowledging the systemic risks of extreme and growing wealth inequality.

This proposal is an attempt to bring a fresh perspective, without a political agenda, to a system that desperately needs one.

*(Tenets: see `index.md`.)*

## Proposals

These proposals are intentionally written in an [Amazon-style "Working Backwards" PR-FAQ format](https://www.aboutamazon.com/news/workplace/an-insider-look-at-amazons-culture-and-processes) by [Matt Sly](https://wwww.mattsly.com). I spent much of my career in technology and product development and wrote many such documents. The format is an effective way to present new ideas, establish clear design tenets, and make assumptions and tradeoffs explicit.

As a major caveat - I am not a career policy professional. I’m a quasi-retired software entrepreneur. I am approaching the U.S. tax code as a product that has accumulated complexity over decades without a clear owner and is not serving its customers well. My goal is to help “refactor” the tax code by simplifying where possible, reducing the hidden costs of complexity and edge cases, and making fiscal tradeoffs legible to both policymakers and the public.

Each proposal can be enacted independently, but they are designed together and can be calibrated as part of a single fiscal system.

#### [Phase 1: Income Tax Reform](phase_1_income_tax_reform_pr_faq.md) Eliminate loopholes and complexity, introduce new top bracket, universal child credit, and a **Lifetime Tax-Free Capital Gains Allowance** with a lifetime rate table. 

#### [Phase 2: Social Security Modernization](social-security-prfaq.md): Restore solvency and protect current and future retirees.

#### Phase 3: American Opportunity Accounts (Coming Soon)

## Fiscal Sustainability Summary

This project is designed to be additive across phases, but it does not replace the need for spending reform.

### **Current Fiscal Baseline (Illustrative)**

| Metric | Current | Sustainable Target | Gap to Close |
| :---- | :---- | :---- | :---- |
| **Federal Deficit** | ~\$1.7T (~6% of GDP) | ~\$840B–1.14T (3–4% of GDP) | ~\$600B–1.12T annually |
| **Over 10 Years** | ~\$17T of deficit | ~\$8.4T–11.4T sustainable | Need to reduce by ~$6.0T–11.2T |

### **Project Impact (Illustrative Annual)**

| Component | Annual Impact | Notes |
| :---- | :---- | :---- |
| **Phase 1** | **\$200–310B** | Base‑broadening and loophole closure |
| **Phase 2** | **\$310–350B** | Long‑run Social Security gap reduction (steady‑state, illustrative) |
| **Interest Savings** | **\$20–50B (near‑term)** | Scales over time with debt avoided and rates |

### **What Remains**

On optimistic assumptions, Phase 1 + Phase 2 + interest savings can close most (or even all) of the near‑term deficit gap. On conservative assumptions, a meaningful gap remains, so **targeted spending cuts and modernization** are still likely needed.

*Note:* Interest savings are small in the early years and grow as avoided debt accumulates. A simple rule of thumb is **interest savings ≈ cumulative debt avoided × average interest rate**.
Example (10‑year, 4%): avoiding $6T of cumulative borrowing implies roughly **$240B/year** in interest savings once fully phased in.





- **Radical simplicity**, so the system can be understood, automated, and debated honestly.  
- **Fueling the climb rather than protecting the summit**, rewarding work, saving, and entrepreneurship instead of complexity or dynastic advantage.  
- **Fiscal durability**, so today’s policies do not quietly shift costs onto future generations.


---

## 2026-08-17 — Prop 40 status check (weekly briefing scan)

- Prop 40 confirmed for the Nov 3, 2026 ballot: one-time 5% tax on net worth ≥ $1B (individuals and trusts), revenue mostly to state healthcare, some to food assistance and education. Sponsor: SEIU-UHW. [CalMatters voter guide](https://calmatters.org/california-voter-guide-2026/proposition-40-billionaire-tax/), [Wikipedia](https://en.wikipedia.org/wiki/2026_California_Proposition_40)
- Opposition committee "Building a Better California" raised $80M+ in Q1 2026, primarily from in-state billionaires. Competing measures Props 41 and 42 are on the same ballot, designed to curtail or invalidate Prop 40 if it passes.
- Academic ammunition: Galle/Gamage/Saez/Shanske expert report on Prop 40 (revenue estimates, avoidance analysis), July 2026 — [PDF at Berkeley](https://eml.berkeley.edu/~saez/galle-gamage-saez-shanskeCAbillionairetaxJuly26.pdf). Useful citation for both the Prop 40 piece and the Field Guide comparison table.
- Buy-borrow-die still in the popular press (Yahoo Finance / 24-7 Wall St. explainers, late July), Newsom's "tax-free lifestyle loan" framing still circulating. The news hook for Buy Save Die has not gone stale.

---

## 2026-09-07 — Weekly briefing news scan

- **STEP Act** (Sensible Taxation and Equity Promotion Act) — Booker, Van Hollen, Sanders, Whitehouse, Warren. Eliminates stepped-up basis at death; $1M per-person exclusion on unrealized gains; 15-year installment payment for illiquid assets. JCT estimate: stepped-up basis costs $72.5B in forgone revenue in 2026 alone. [Booker press release](https://www.booker.senate.gov/news/press/booker-van-hollen-and-colleagues-announce-new-legislation-to-close-the-stepped-up-basis-tax-loophole), [STEP Act one-pager](https://www.vanhollen.senate.gov/imo/media/doc/One%20pager%20-%20STEP%20Act.pdf). This is a blunter version of LGF's death-as-realization rule (no phase-in, no borrowing/gift legs) — same "Congress keeps arriving at pieces of LGF independently" hook already used for ROBINHOOD Act.
- **Prop 40 (CA billionaire tax):** LA Times editorial (Sept 2026) came out against — "poorly drafted," "insufficient guardrails," narrowly channels revenue to healthcare interests (risk of subsidizing insurers/drugmakers/hospitals) while ignoring education, housing, homelessness, wildfire, public safety. [Editorial summary](https://www.biasly.com/news/editorial-vote-no-on-prop-40-it-ignores-education-housing-and-safety/), [Wikipedia](https://en.wikipedia.org/wiki/2026_California_Proposition_40). Notable: opposition now includes a mainstream/left-leaning editorial board on process grounds, not just billionaire self-interest — reinforces the "right villain, wrong weapon" framing (bad tax design undercuts a good diagnosis) rather than "billionaires bought the No campaign."
- Federal estate tax exemption confirmed at $15M / $30M (indexed) under OBBBA, permanent (no 2026 sunset) — matches the figures already used in the pending.md estate-tax-floor analysis.

---

## 2026-09-14 — Weekly briefing news scan

- **Prop 40 is now genuinely competitive, not a lock.** UC Berkeley IGS poll: 48% support / 41% oppose / 11% undecided. [Berkeley IGS release](https://vcresearch.berkeley.edu/news/california-prop-40-billionaire-tax-holds-lead-new-uc-berkeley-igs-poll), [The Hill](https://thehill.com/homenews/campaign/6033661-prop-40-billionair-tax-poll/).
- **New this week: the left is visibly splitting on Prop 40.** Fortune (Sept 2) — San Francisco Democrats breaking with the state party over the measure, on design/administrability grounds, not billionaire-funded opposition. [Fortune](https://fortune.com/2026/09/02/san-francisco-democrats-bilionaire-tax-prop-40/). Sergey Brin has personally put $100M+ into the No campaign — useful as the "even the opposition doesn't want to be seen defending billionaires, they're arguing the mechanism instead" detail. Stacks with the LA Times editorial logged last week — two independent left-of-center objections now, both about design (illiquidity, earmarking), not who it targets. Strengthens the October "right villain, wrong weapon" piece's central claim and gives it a live news peg through the Nov 3 vote.

---

## 2026-10-05 — Weekly briefing news scan

- Bloomberg Tax opinion, "The Real Capital Gains Tax Loophole Isn't Borrowing—It's Dying" — same thesis as Buy Save Die (death exit is the main event). Link/cite or respond; confirms hook is live. [Bloomberg Tax](https://news.bloombergtax.com/daily-tax-report/the-real-capital-gains-tax-loophole-isnt-borrowing-its-dying)
- Prop 40 (CA billionaire tax) vote is Nov 3, ~4 weeks out; NBC poll: voters back it but it falls short of majority; Berkeley IGS earlier 48/41. [NBC](https://www.nbcnews.com/politics/2026-election/california-poll-voters-back-billionaire-tax-proposal-falls-short-major-rcna600354)
- 24/7 Wall St (Oct 4): $600K home sale taxed as pure profit w/o receipts — minor hook for basis/recordkeeping complexity argument (LGF exemption covers it). 

## 2026-10-20 — Riedl (Brookings), "The progressive case for Social Security and Medicare reform"

[Link](https://www.brookings.edu/articles/the-progressive-case-for-social-security-and-medicare-reform/) · Jessica Riedl, Oct 14, 2026. Parked-topic reference (FICA/SS), plus two numbers that bear on LGF.

- Trust funds: SS insolvent 2032, Medicare HI 2033. 2026 combined cash shortfall $847B (2.7% GDP), ~half the deficit. 30-yr shortfall $157T ($109T Medicare, $48T SS); ~77-80% of projected deficits.
- Uncapping payroll tax (cap $184,500) raises ~0.9% GDP, closes ~3/5 of the 1.5% SS gap; Trustees: back in deficit within ~3 years. **Contradicts our old Phase 2 sell above ("fixes it for 75+ years").** Don't reuse that line.
- Per-person federal spend: $43,700/retiree vs $4,300/child (10:1, Penn-Wharton 2025). Caveat: federal only; K-12 is mostly state/local, so the true ratio is lower.
- Senior poverty 9.9% (6-7% adjusted) vs 14.3% children. $5.6T/10yr of benefits to seniors with pre-benefit income >$100K.
- Tax-the-rich menu: all combined ~3.5% GDP (~2.5% after interactions) vs 5.4% long-run need. **Cap gains/dividends as ordinary income for high earners: only 0.16% GDP.** Implication for LGF: pitch it on fairness/simplicity/buy-borrow-die, not as a fiscal fix.
- Middle-class options earmarked to seniors: +10pt payroll 3.74%, +10pt income 3.47%, 20% VAT 2.80%.
- Full PDF: `research/ProgressiveCaseforSSandMedicareReform_Rield_202610.pdf`.
- Lifetime value (Urban/Steuerle-Smith, avg two-earner couple turning 65 in 2025, NPV): SS taxes $824K vs benefits $874K (+6%); Medicare taxes $225K vs net benefits $722K (3.2x). The "50%+ more than contributed" headline is almost all Medicare. High earners typically lose on SS alone.
- Benefit $ to households with pre-SS income >$100K, next 10 yrs: $4.3T SS + $1.2T Medicare B/D subsidy = $5.6T ($2.0T for >$200K). Max couple benefit: US $93K vs France $69K, Canada $44K, UK $34K (PPP, CRFB).
- Her high-earner menu (10-yr savings, overlapping, not additive):

| Policy | Savings |
|---|---|
| Medicare B/D premiums 25%→40% above $75K/$150K; 35-85%→65-95% higher up | ~$415B |
| No SS COLA above $100K/$200K household income | ~$470B; >25% of annual SS gap by 2056 |
| Cap SS at $100K/couple (CRFB) | $100-190B; indexed version closes 1/5 of 75-yr gap |
| IRMAA-style SS cuts: -15% at $200-300K couple, -30% $300-500K, -40% $500-750K, -50% above | ~$700B |
| Tax 100% of SS above $100K/$125K | ~$250B |
| Future retirees: top PIA factor 15%→5% | 0.17% GDP by yr 30 |
| Future retirees: progressive price indexing, top 40% | 0.3% GDP by yr 30 |

- Gross sum ~$2.0T/10yr (~$200B/yr) before overlap vs a 2036 shortfall of $2.7T/yr. Her own caveat: high-earner trims can't close the gap; eligibility age, broad benefit cuts, and taxes still required. She doesn't size that middle-class piece.
- Other positions: no grandfathering of boomers (window closed); eliminate SS payroll tax from age 62; "a program for the poor is a poor program" rebutted with existing IRMAA/benefit taxation precedent.
- **LGF link:** every means test above keys on *realized* retirement income. Buy-borrow-die retirees (live on SBLOC, never sell) show low income and keep full benefits and premium subsidies. Loan-as-realization is what makes her means tests work at the top. Also, if her brackets work like IRMAA (cliffs; paper doesn't say), that's a simplicity-tenet problem: -15% at $200K = ~$15K lost on $1 of income for a $100K-benefit couple.

## 2026-10-26 — Weekly briefing news scan

- Prop 40 support is sliding. UC Berkeley IGS (Sept 28 coverage, Sacramento Bee via CPA Practice Advisor): Prop 40 at 45% (down from 52% in March); Prop 41 37%, Prop 42 43%, >1 in 5 undecided on 41/42. Props 41 and 42 would effectively block 40 if they pass with more votes. IGS co-director: new-tax measures under 50% this close to election tend to fail. [Link](https://www.cpapracticeadvisor.com/?p=190618)
- Money: opponents >$195M vs backers ~$36M (~5:1). Brin $102M to Building a Better California; 18+ other billionaires on the committee (IPS tally). Opponents also include Newsom, Planned Parenthood of CA, CMA, Hoover economists. Vote is Nov 3 (8 days).

## 2026-11-01 — Sarin, NYT Opinion: "The Trouble With This Popular Progressive Idea"

[Link](https://www.nytimes.com/2026/10/30/opinion/billionaire-wealth-tax-california.html) · Natasha Sarin, "The Opinions" video/podcast transcript, Oct 30, 2026. PDF: `research/Opinion | The Trouble With This Popular Progressive Idea - The New York Times.pdf`. Cited in `prop-40-canary.md` (published 2026-11-01).

- Position: billionaires "should absolutely be paying a lot more in taxes," but Prop 40 "will backfire."
- Three problems: (1) flight: seven billionaires have left, "already a third of the entire revenue" Prop 40 could raise; Stanford researchers project a net revenue loss; retroactivity legally shaky; (2) valuation: formula relies on financial statements many private companies don't prepare, with exploitable discretion; (3) liquidity: paying 5% often means selling stakes, sometimes legally restricted.
- Federal wealth tax has the same problems plus constitutional risk with a 6-3 Court.
- Her fixes: estate tax with "real bite"; higher corporate tax; tax borrowing against stock ("It's crazy that the very wealthy can borrow to buy yachts or mega-mansions, and ultimately never see any tax bill at all").
- Closing line, useful for 2028 framing: "if we spend a lot of time and political capital talking about an approach that doesn't work in wealth taxation, we lose the opportunity to talk about the approaches that actually will."
- LGF fit: 2 of her 3 fixes overlap (death, borrowing), but she strengthens the estate tax where LGF replaces it with realization at death. Corporate tax is out of LGF scope. Potential outreach contact.

## 2026-11-08 — MVP borrowing-realization rule: measurement test cases

**Question:** what does a standalone "MVP" loan-as-realization law look like if it passes *before* the LGF lifetime exemption (current-law rates, no $2M cushion)?

**Key finding:** the published Rule A (full unrealized gain on pledged collateral is realized) only works because the $2M exemption absorbs small cases. Strip the exemption and it taxes HELOCs and plain refis. The exemption was masking the flaw.

**Three measurement rules compared:**
- **A. Collateral gain** (published `technical_spec.md`): all unrealized gain on pledged collateral realized.
- **B. Gain-equal-to-loan** (Ackman 2024 / Gallego ROBINHOOD): deemed sale of collateral equal to loan amount. Gallego text is harsher (gain = full loan).
- **C. Debt in excess of basis:** secured debt minus adjusted basis of the collateral is gain; basis steps up by that amount. Precedent: §357(c), partnership §731/§752.

**Test cases** (15% rate for homeowners/investor, 23.8% founder; mortgages 80% LTV, 6.5%, 30yr, ~94% of principal left after 5 years):

| Case | Facts | A | B | C |
|---|---|---|---|---|
| 1. New purchase | basis = value | $0 | $0 | $0 |
| 2. Renovation HELOC | basis $600K, value $850K, ~$449K mortgage + $120K HELOC = $569K | $250K gain, $37.5K tax | $35K gain, $5.3K | $0 |
| 3a. Rate-and-term refi | basis $750K, value $1M, ~$562K refinanced | $250K, $37.5K | $140K, $21K | $0 |
| 3b. Cash-out refi to $800K | | $250K, $37.5K | $200K, $30K | $50K, $7.5K ($0 with §121 add-on) |
| 4. Founder | $20M FMV, $0 basis, $1.5M loan | $20M, $4.76M (317% of proceeds) | $1.5M, $357K | $1.5M, $357K |
| 5. Stocks fund a business | $1M value, $500K basis, $300K loan | $500K, $75K | $150K, $22.5K | $0 |

**Properties of Rule C:**
- No collateral valuation needed (basis and debt are both known). Removes the illiquid-valuation / LTV-floor machinery.
- Basis step-up is the high-water mark: repay/re-borrow and refis never re-taxed. No separate ledger.
- Self-targeting: ordinary borrowers rarely exceed basis; near-zero-basis holders (founders, Musk-style) hit it from dollar one.
- Borrowing becomes tax-equivalent to a secondary sale (case 4).
- Changes the published LGF billionaire example: $10M pledge, $2M basis, $5M loan → $3M deemed gain (~$1.11M at 37%) vs. $8M ($2.96M) under A.

**Primary-residence add-on:** threshold = basis + §121 amount ($250K/$500K). Not a new carve-out: it keeps borrowing from being taxed worse than selling. No double dip: total taxed across borrow-then-sell = sell-only (P − basis − §121).

**Claude recommendation (not decided):** adopt C + §121 add-on for the MVP and likely for the full LGF. Would resolve most of both 2026-07-23 open questions (measurement rule; residences/exemption-burning). Decision requires editing published spec + LGF essay.

**Other cases to resolve:**
- **Rental real estate cash-out refi** (depreciated basis; e.g. bought $1M, basis ~$550K, worth $2.5M, refi $1.75M → $1.2M excess, ~$300K tax). The case that decides whether the MVP survives; opponent is the real estate lobby.
- Margin accounts: measure at highest annual balance (avoid Jan-borrow/Dec-repay).
- Life insurance policy loans / PPLI: covered by C (loans above premiums paid).
- Holding-company/LLC wrapper: look through investment-holding entities; exclude operating-business borrowing (by borrower, not purpose).
- Unsecured loans to UHNW: deem unsecured debt above ~$5M secured by borrower's assets (number TBD).
- Third-party pledges (parent pledges stock for kid's mortgage): pledgor realizes.
- Prepaid variable forwards / non-recourse: treat as sales (§1259 partial today).
- Character carries over under current law: holding period, QSBS (could exempt case 4), 28% collectibles, §1250 recapture.
- Underwater collateral: no deemed loss. Retirement-account loans: excluded.

**Devil's advocate on MVP sequencing:** borrowing-only raises ~$10B/yr (Yale BL universal deemed realization, $102B/10yr) vs. $75-100B/yr for death-as-realization (repo estimate). Borrowing-first is a political play (Ackman/Gallego cover, no exemption needed, builds lender/basis reporting plumbing), not a revenue play. If a STEP-style death bill gains traction, lead with that.

**Political status (as of 2026-11-08):** Democrats won both chambers in the 2026 midterms (120th Congress convenes 2027-01-03); Wyden expected to chair Finance, Neal Ways & Means. Trump retains veto through Jan 2029. ROBINHOOD (S.4662) sits in Senate Finance, no action. House sponsor Goldman lost his June primary to Brad Lander, so the House companion needs a new sponsor.

## 2026-11-08 — Death-as-realization as the MVP (vs. borrowing-first)

**Question:** is death-as-realization a better MVP than loan-as-realization? If death realizes, is borrowing "just deferral"?

**Precedent:**
| Year | Event | Outcome |
|---|---|---|
| 1972 | Canada: deemed disposition at death, spousal rollover, 21-year deemed disposition for trusts; federal estate tax repealed at the same time | In force 54 years |
| 1976 | US Tax Reform Act: carryover basis at death | Delayed 1978, repealed 1980 before taking effect (basis-records complaints) |
| 2008 | US §877A expatriation exit tax: deemed sale of all property | In force; live US precedent for deemed realization without a sale |
| 2010 | US §1022 modified carryover basis (elective, 2010 decedents only) | One year |
| 2015 | Obama FY16 budget: gains taxed at death, $100K exclusion | Not enacted |
| 2021 | Biden AFP ($1M exclusion); STEP Act (Van Hollen) + House companion H.R. 2286 (Pascrell) | Dropped by W&M Sept 2021 under a Dem trifecta; farm groups incl. National Farmers Union opposed |
| 2026 | STEP Act reintroduced (Booker, Van Hollen, Sanders, Whitehouse, Warren): $1M exclusion, 15-yr installments | No action (see 2026-09-07 note) |

JCT: step-up costs $72.5B forgone revenue in 2026 (via PGPF).

**Why 2021 failed (interpretation):** stacked on top of the estate tax ("two death taxes"), $1M exclusion reached midsize farms, no trade offered. Canada 1972 paired deemed disposition with estate-tax repeal. LGF's swap (repeal estate tax, $2M/$4M exemption, spousal rollover, installments) is the 2021 failure's fix.

**Is borrowing "just deferral" once death realizes?** Right in kind, understated in size. $8M gain at 23.8% = $1.9M tax. Paid at death in 20 years, PV = $0.72M at 5% (62% reduction) or $0.49M at 7% (74%). But it's the same deferral every never-seller gets (repo rejected MTM/deferral charge 2026-10-14); borrowing only adds consumption during it, and loan interest (~5-7%) roughly offsets the time-value gain. Yale BL: the fundamental driver of buy-borrow-die is step-up. Conclusion: with death realization, the borrowing rule is a secondary leg; without it, the borrowing rule is mostly symbolic.

**Claude recommendation (not decided):** death-as-realization paired with estate-tax repeal is the higher-value MVP (~5-7x revenue of borrowing-only). Must-haves in a death MVP: gift realization (else generational deferral via carryover), a trust rule (Canada's 21-year deemed disposition) or dynasty trusts never "die", spousal rollover, installment payment for illiquid assets. Borrowing-first remains the cheaper political appetizer.

## 2026-11-08 — Biden Greenbook (FY22-FY25) deemed realization: estate tax interaction

- Gains tax at death was **deductible** on the estate tax return (Sec. 2053-style), **not creditable**. Estate tax retained alongside. Same in STEP Act.
- Other features: $1M exclusion per person, portable to spouse; §121 home exclusion kept; tangible personal property excluded; spousal transfers carry over basis; charity exempt; family-owned/operated businesses defer until sold or no longer family-run; 15-year fixed-rate installments for illiquid assets; trusts realize every 90 years (first test 12/31/2030).
- Not "LGF with a death-only exemption": lifetime sales stayed taxed from dollar one (ordinary rates above $1M AGI). The $1M was death-only.
- Stacking math: a zero-basis dollar at 43.4% gains tax + 40% estate tax on the after-tax remainder = ~66% combined. With a credit instead, the combined rate = the higher of the two (~43.4%).
- Matt's proposed compromise (credit the gains tax against the estate tax) = the "estate tax as minimum tax at death" option already recommended in `pending.md` (2026-08-27), still not in decisions-log. No prior US proposal found that uses a credit; Biden and STEP both used a deduction.

## 2026-11-08 — Who bears LGF death realization under the estate-tax credit design?

Single decedent, all-gain estate, LGF $2M/$6M/37%, estate tax 40% over $15M, LGF credited against estate tax (total = max of the two).

| Estate | LGF | Estate tax (statutory) | Total w/ credit | Increase vs statutory | Today, planned (essay: 10-15%; dynasty 6-10%) |
|---|---|---|---|---|---|
| $5M | $0.42M | $0 | $0.42M | +$0.42M | $0 |
| $15M | $4.07M | $0 | $4.07M | +$4.07M | $0 |
| $50M | $17.0M | $14.0M | $17.0M | +$3.0M | ~$5-7.5M |
| $100M | $35.5M | $34.0M | $35.5M | +$1.5M | ~$10-15M |
| $150M | $54.0M | $54.0M | $54.0M | ~$0 | ~$15-22M |
| $500M | $183.5M | $194.0M | $194.0M | $0 | ~$30-50M |

Breakeven (LGF = statutory estate tax): ~$151M single, ~$301M couple at second death. Matt's intuition holds vs. **statutory** estate tax (increment shrinks to $0 above ~$150M). It fails vs. **actual** (post-planning) estate tax: the LGF portion is hard to plan around (death realization at FMV, donor/heir valuation tension, gift realization on GRAT/trust funding), so the largest estates see the biggest absolute and percentage-point increases. Politics vs. economics: the $2M-$15M group is newly taxed (0 → something), i.e. the 2021 STEP coalition (farms, small business, upper-middle); the uber-rich bear most dollars. High-basis estates: lower LGF, estate tax floor binds sooner.

## 2026-11-08 — Does realization actually close today's estate planning? (audit of the "3-5x" claim)

Matt's test: the credit design is only palatable if LGF really collects from >$15M estates that pay 6-15% today; otherwise it barely touches them and hits <$15M hard.

**Channel-by-channel vs. current spec:**
| Channel (today) | LGF effect | Spec status |
|---|---|---|
| Step-up at death | Closed | Solid |
| Lifetime gifts using $15M exemption | Gain taxed at gift; post-gift growth caught at next realization | Solid |
| GRATs / sales to IDGTs (irrevocable *grantor* trusts) | Closed ONLY if transfer to an irrevocable trust realizes regardless of grantor status, or grantor death realizes trust assets | **Ambiguous.** Spec :99 says irrevocable = realization, but its governing "tax owner" principle (and pending.md "different taxpayer" test) exempts grantor trusts. Biden Greenbook and STEP both explicitly caught grantor trusts. |
| Dynasty trusts (non-grantor) | Deferred until "death of each generation's primary beneficiary" | **Weak.** "Primary beneficiary" gameable (young/discretionary beneficiaries). Canada: fixed 21-year clock; Biden: 90-year. Existing trusts not addressed in transition rules. |
| Valuation discounts (FLP, minority, marketability) | Converted from permanent saving to deferral (heir's lower basis taxed later) | Partial. Estate-tax floor portion still fully discountable under credit design. |
| PPLI / ILITs | Untouched: §101 death benefit excluded, inside build-up never taxed | **Missing.** |
| Buy-borrow-die | Borrowing rule | Solid (measurement rule open) |

**Stylized $500M family, $400M gain:** today $300M already frozen into IDGT/dynasty trusts via GRATs and note sales; $200M in estate, 30% FLP discount → $140M taxable → ~$50M estate tax.
- Scenario A (grantor trusts realize at death; discount → deferral): estate portion max($35.5M LGF, $50M estate) = $50M + trust gains $240M × 37% = $88.8M → **~$139M at death** + ~$22M deferred (discount clawback). ~2.8x today.
- Scenario B (grantor trusts escape as "same tax owner"): **~$50M at death = today.** Trust gains deferred to next generation's clock.
- Design note: credit should be limited to LGF tax on assets included in the gross estate, or trust-asset LGF wipes the floor.

**Fixes needed before the published 3-5x claim is safe:** (1) irrevocable-trust transfers realize regardless of grantor-trust status (or grantor-trust status ignored for realization); (2) fixed periodic clock for all trusts (21-yr Canada or similar), applied to existing trusts with a phase-in (Biden used a 1940 test date → first recognition 2030); (3) life insurance: tax inside build-up at death for investment-oriented policies (PPLI) above a size; (4) consider look-through valuation for family-controlled investment entities. Candidate open-questions entries.

## 2026-11-09 — Fixes to make the estate tax hit its intent (at the $15M exemption)

Context: "Richard" prompt (65, $300M, $195M gain) — mainstream planning drives the effective rate to roughly mid-single digits over 20 years vs ~38% with no planning, and the dynasty trust then never pays transfer tax again.

| Technique | Fix | Precedent / status |
|---|---|---|
| Zeroed-out rolling GRATs | 10-yr minimum term; remainder ≥ greater of 25% or $500K; no declining annuities | For the 99.5% Act (Sanders, 2021); Obama Greenbooks; Wyden GRAT bill (Apr 2026) |
| Sales to IDGTs, swap power, tax burn | Grantor-trust assets included in grantor's estate; grantor↔grantor-trust sales are realization events; grantor's payment of trust income tax = gift | Biden Greenbooks FY23-25; House W&M Sept 2021 draft (dropped before House passage) |
| Valuation discounts (FLP/LLC, nonvoting recap) | No discounts on nonbusiness/passive assets; family-attribution (no minority discount when family controls); value recap shares pro rata | 99.5% Act Sec. 6; W&M 2021 (nonbusiness only); §2704 proposed regs 2016, withdrawn 2017 |
| Dynasty trusts (GST exemption forever) | Limit GST exemption to 50 yrs (99.5% Act) or 90 (Obama); or periodic generational tax; apply to existing trusts prospectively | Proposed repeatedly; never enacted |
| PPLI | Private placement contracts not treated as insurance; applies to existing contracts (180-day cure) | Wyden PPLI Abuse Act, S.4279 (Apr 13, 2026) |
| Crummey annual-exclusion multiplication | Per-donor cap on annual-exclusion gifts to trusts/illiquid interests | Obama Greenbooks; 99.5% Act |
| Step-up on estate assets | Not fixable inside the estate tax — income-tax side (carryover basis or death realization) | STEP Act; Biden; LGF |

Interpretation: with fixes 1-6, Richard's effective transfer rate ≈ 36-38% (only the $15M exemption gift and its growth escape), and that IS the estate tax's intent. Step-up remains but is arguably the quid pro quo for a 40% estate tax that actually collects. Step-up is a pure loophole only below the exemption or where the estate tax is avoided — which is exactly what the LGF + estate-tax credit (max of the two) design captures. Fixes 2, 4, 5 are needed under any regime (estate tax, LGF, or credit hybrid) — the no-regrets core. Every fix has been proposed since ~2009-2013; none enacted, including under the 2021 trifecta.

## 2026-11-09 — Six-way comparison incl. Batchelder (inheritance-as-income)

Prior work: pending.md 2026-08-27 (fork donor- vs recipient-side; Matt chose stacking LGF + inheritance-as-income for earned/appreciated parity; Walton test; muni hole).

Richard at 85 (~$1B family wealth, ~$850M gain), 37% top rate, 11 heirs:
| Option | Richard eff. rate | Dynasty multiple/gen (steady state, 3% real, 30 yr) | Muni/cash hole |
|---|---|---|---|
| A Current law, planned | ~5% | ~2.3x | open |
| B Estate tax + fixes 1-6 | ~39% | 1.48x | closed |
| C LGF + estate repeal (published) | ~31% | 1.92x | OPEN |
| D LGF + estate floor (credit) + fixes | ~39% | 1.48x | closed |
| E Batchelder only (repeal, recipient income tax, FMV basis) | ~36-37% | 1.55x | closed |
| F LGF + inheritance-as-income stacked | ~53-56% | 1.21x | closed |

**Correction to pending.md Walton figure:** "shrinks ~24% per generation" under stacking assumed zero basis every generation. In steady state (heir basis = FMV at each death, so LGF only taxes one generation's growth ≈ 22% of wealth at g=3%/30yr), stacking yields ~1.21x/generation: slows dynasties, doesn't shrink them. First-generation (zero-basis founder) multiple is ~0.98x.

Trust rules (grantor-trust inclusion, fixed clock, PPLI) needed under E and F too: a dynasty trust that never distributes defers recipient-side tax indefinitely.

## 2026-11-16 — Prop 40 result (weekly-briefing news scan)

- **Prop 40 failed 52.8% to 47.2%** (AP call, Nov 9). One-time 5% billionaire tax; SEIU-UHW claimed ~$100B. Source: [CalMatters](https://calmatters.org/politics/elections/2026/11/prop-40-billionaire-tax-defeated/), [NPR](https://www.npr.org/2026/11/09/g-s1-151625/california-billionaire-tax-referendum), [WaPo](https://www.washingtonpost.com/politics/2026/11/09/california-proposition-40-wealth-tax-billionaires-live-election-results/).
- Spending: No side $378.4M (incl. $102M from Sergey Brin) vs. Yes $33.5M (~11:1).
- **Prop 42** (Newsom-endorsed counter-measure barring taxes on personal savings, assets, retirement holdings) led 51.6% to 48.4% as of Nov 9 evening. Final result and exact text not yet verified — check whether its language reaches realization-at-death or borrowing-as-realization (income-tax events) or only annual asset levies.
- SEIU-UHW (Dave Regan): will try again in 2028 if the Legislature "fails to deliver." Khanna: would back it again; Nov 4 op-ed calling for a federal billionaire tax. Newsom cited LAO estimate of revenue loss "less than $1 billion per year" from flight.
- Federal: Tax Foundation preview of Democratic-Congress tax policy for 2027: https://taxfoundation.org/blog/democratic-congress-tax-policy-2027/ (not yet read). Wyden Billionaires Income Tax Act = S.2845 (119th).

## 2026-11-23 — Weekly news scan: Prop 42 text, Gates, federal outlook

- **Prop 42 passed** (~51.3% per AP via [CalMatters, Nov 14](https://calmatters.org/politics/elections/2026/11/tax-the-rich-ballot-measures/)). Resolves the 2026-11-16 open item. Prop 3 (top bracket above ~$360K made permanent) passed with ~59%. Prop 40 opposition spent ~$378M.
- **Prop 42 text** ([title/summary + LAO](https://vig.cdn.sos.ca.gov/2026/general/pdf/prop42-title-summ-analysis.pdf), [full text](https://vig.cdn.sos.ca.gov/2026/general/pdf/prop42-text-proposed-laws.pdf)): new Art. VIII bars any new tax on "the ownership or control" of retirement holdings, individually owned assets, and personal savings; defined term covers "all personal property, whether tangible or intangible" (financial assets, business interests, digital assets, IP). Also bars taxes that impose retroactive liability based on prior "conduct, activities, or a status." Grandfathers taxes in effect by 12/31/2025; excludes real property.
  - Silent on income, realization, death, borrowing. Its own findings (Sec. 2(d)) say Californians already pay income and capital gains tax when they sell or realize gains, which frames realization-based income taxes as outside the ban. LAO: state taxes income from assets, "no tax for simply owning those assets."
  - Risk for `prop-40-canary.md`'s California compromise: a challenger could argue deemed realization at death = tax triggered by a "status," or an unrealized-gains tax = tax on "ownership." Unresolved; a court question. Borrowing-as-realization (a cash-out event) looks safer than death.
- **Bill Gates** (FT interview via [Fortune, Nov 6](https://fortune.com/2026/11/06/bill-gates-tax-wealthy-billionaires-ai-inequality/)): governments, not philanthropy, must handle inequality; philanthropy is "voluntary in nature"; supports the ability to tax billionaires in an AI world. Direct hook for the Charity Exit / Madoff thread.
- **Federal 2027 outlook** ([WealthManagement, Nov 17](https://www.wealthmanagement.com/high-net-worth/what-the-next-two-years-hold-for-wealth-taxes)): OBBBA estate exemption indexed to $15.48M/person for 2027; annual gift exclusion $20K. Warren Ultra-Millionaire Tax Act reintroduced March 2026 (2% above $50M, +1% above $1B, 40% exit tax, 45+ cosponsors). Sanders/Khanna 5% billionaire wealth tax. Author expects deemed-realization-at-death, grantor-trust, 10-yr GRAT, dynasty-trust and valuation-discount provisions to be reintroduced; expects hearings/votes in 2027 but no law over a veto.
- Not yet read: [CNBC Nov 5, "Democrats plan taxes on wealthy"](https://www.cnbc.com/2026/11/05/as-california-billionaire-tax-fizzles-democrats-plan-taxes-on-wealthy.html) (fetch failed); Tax Foundation 2027 preview (still unread from 11-16).

## 2026-11-30 — Weekly news scan: 2027 agenda reads, Barnes broad-base wealth tax, Sanders

- **Tax Foundation 2027 preview** (Lautz & Watson, [Nov 4](https://taxfoundation.org/blog/democratic-congress-tax-policy-2027/)) — now read (open item from 11-16). Capital-gains items on the Dem menu: Markey Equal Tax Act, **ending step-up**, annual unrealized-gains tax for very-high-net-worth (Jayapal/Warren, 45 lawmakers). Other: ACA credits (~$350B/10yr), CTC to $3,000+ (2021 restore >$500B), childless EITC ($60-120B), Van Hollen 12% surtax >$1M, corporate rate (Booker). OBBBA tips/overtime/auto/senior deductions expire 12/31/2028 ($577.3B/10yr to extend). No mention of borrowing-as-realization or GRAT/grantor-trust fixes.
- **Forvis Mazars "From the Hill"** ([Nov 17](https://www.forvismazars.us/forsights/2026/11/from-the-hill-november-17-2026)): Wyden's stated Finance priorities = IRS oversight, clean-energy credits, Trump IRS settlement, data-center excise tax; open to raising the payroll cap. **Step-up/estate not on his opening list.** Neal (W&M): tariffs, ACA, Medicaid; reconciliation under consideration. Sanders: wealth tax in "first 100 days." Ken Kies: "absolutely nothing" on tax in two years.
- **Peter Barnes** (ex-Treasury intl tax counsel, Duke) via [Fortune/Yahoo, Nov 28](https://finance.yahoo.com/economy/policy/articles/billionaire-only-wealth-taxes-class-115300715.html): billionaire-only wealth taxes are "class warfare"; proposes ~0.5% on households with $10-15M+; says reforming step-up and estate/gift rules would do more for inequality than a wealth tax. Sanders-Khanna "Make Billionaires Pay Their Fair Share Act" = 5% annual on net worth >$1B, 938 billionaires per sponsors. Moore v. US (2024) left realization question open.
- **Sanders** (X, Nov 27; via [Townhall, Nov 28](https://townhall.com/news/scott-mcclallen/2026/11/28/bernies-cure-for-everything-more-of-your-money-n2687164)): 5% billionaire wealth tax to fund childcare, Medicare dental/vision/hearing, homelessness, $60K teacher pay; also scrap the payroll cap. SSA trust fund depletion projected 2032 (78% payable, June 2026 Trustees).

## 2026-12-07 — Weekly news scan: Sanders-Khanna push, Northern Trust "step-up instead" quote, Hungary

- **Fortune, Dec 6** ([link](https://fortune.com/2026/12/06/billionaire-wealth-tax-california-prop-40-sanders-khanna/)): post-Prop 40, Sanders/Khanna pushing the 5% annual tax on net worth >$1B (Make Billionaires Pay Their Fair Share Act, introduced March 2026). Saez-Zucman score ~$4.4T/10yr; experts cite 10-33% revenue loss to avoidance/valuation. Chester Spatt (CMU): illiquid assets "hard to measure," forced sales of appreciated stock. Moore v. US (2024) left realization/wealth-tax question open; Carolyn Schenck (Caplin & Drysdale): "immediate and serious constitutional challenge."
- **Jane Ditelberg (Northern Trust)** in the same piece: alternatives = higher estate/gift taxes, higher cap-gains rates for the wealthy, **changing step-up in basis**; "lack the annual reach" but could raise comparable revenue and are easier to implement on existing structures. Mainstream wealth-management voice making the LGF argument.
- Quotes: Lee: "I honestly don't see a wealth tax bill passing." Juven Jacob: bill is an "agenda setting tool" ahead of 2028.
- **Hungary**: new (Magyar) government advancing a 1% / 1.5% annual wealth tax on the ultra-rich; economy minister backed it Dec 4 ([Euronews](https://www.euronews.com/2026/12/04/hungarys-economy-minister-backs-controversial-wealth-tax-pledges-to-pay-it-with-great-plea); [Bloomberg Tax](https://news.bloombergtax.com/daily-tax-report/hungary-adopts-wealth-tax-as-europe-targets-growing-inequality)). Zucman calling it a world first. Counter-data point for the "Europe repealed its wealth taxes" line; verify enactment status before citing.
- Gary Stevenson via Benzinga (Dec): taxing Musk/Bezos 40% and fortunes still outgrow the economy. Not verified; skip.


## Inheritance as income: who else, and is it actually harder to avoid? (2026-12-07)

**Who's proposing it.** No current federal bill found that taxes inheritances as income to heirs. Intellectual home is Lily Batchelder (Hamilton Project 2007 and 2020; Treasury Asst. Sec. for Tax Policy 2021-25). TPC scored the 2020 version (income + payroll on lifetime inheritances above the exemption) at ~$340B/decade at $2.5M, ~$917B at $1M, ~$1.4T at $500K. Wyden's live trust work is an estate-tax repair, not an inheritance tax: Fair Trusts for Fiscal Responsibility Act (Murray + Wyden, Apr 2026), annual withholding on trust assets above $50M (1% / 1.5% / 2% / 3% brackets up to $1B+), refundable against estate tax, capped at the estate tax owed. Van Hollen's STEP Act is step-up repeal (closest to LGF Rule 3), not an inheritance tax.

**Evidence it's less avoidable than the estate tax.** Weaker than we'd like.
- OECD (2021), *Inheritance Taxation in OECD Countries*: most OECD countries that tax transfers use recipient-based taxes; only the US, UK, Denmark, Korea use estate taxes. Finds recipient-based taxes more equitable, encourage splitting estates, and that well-designed transfer taxes raise revenue at lower efficiency/admin cost than alternatives. BUT: bases are riddled with reliefs everywhere, inter vivos gifts are a common hole, and wealthy-taxpayer planning/migration is documented. Avoidance is a function of base design, not of who pays.
- Batchelder (2007) claims lower compliance costs and better efficiency; this is the advocate's design argument, not an empirical result.
- Galle, Gamage & Lord, "Taxing Dynasties" (2026, Vermont legislature testimony): $4.1-6.9T held in trusts perpetually exempt from transfer tax; 57-70% of trust wealth escapes via the GST exemption being measured at funding, not distribution. Names Batchelder's proposals as valuable but insufficient because they don't fix the trust/GST timing problem. Proposes ~1% annual withholding on trust wealth, creditable against later transfer tax.
- Critic: Turney Berry (estate planner, Trusts & Estates) argues an inheritance tax would need the same special rules and be no less of a mess.
- Live example: Ireland's Capital Acquisitions Tax, a recipient-based lifetime tax with group thresholds by relationship. Worth a look for real-world avoidance data.

**Implication for us.** The defensible claim is narrow: LGF + inheritance-as-income removes step-up (the main planning motive) and the valuation-discount game at death (LGF taxes at FMV anyway), and targets concentration per heir. It does NOT by itself fix trusts. Pair it with a Fair-Trusts-style annual withholding credited against beneficiaries' inheritance tax.

## Country comparison: two-step design (LGF death realization + Lifetime Inheritance Ledger) (2026-12-08)

No country does both steps. The design is Canada (step 1) + Ireland (step 2) + a UK/Murray-Wyden-style trust charge.

| Design element | Closest model | Fit |
|---|---|---|
| Death = realization | Canada (deemed disposition since 1972, spousal rollover) | Very close |
| Gifts = realization at FMV | Canada | Same |
| Recipient taxed on lifetime receipts above an exclusion | Ireland, Capital Acquisitions Tax (lifetime aggregation since 5 Dec 1991, 33% above group threshold; Group A child threshold €400K before Oct 2026) | Very close; Ireland varies the threshold by relationship, we use one number |
| File only near the threshold | Ireland (CAT return required at 80% of group threshold) | Borrowed directly |
| Trust charge | UK relevant-property 10-year charge (up to 6%, from memory; verify); Murray/Wyden Fair Trusts Act annual withholding | Similar purpose |
| Per-recipient, non-multiplying small-gift de minimis | None (Ireland €3K, UK £3K frozen since 1981, US $19K: all per donor) | Novel |
| Lifetime, no reset | Ireland | Germany's 10-year renewing €400K child allowance is the anti-model |

**The honest weak spot (verify before publishing).** International norm is to pick one step. Canada chose gains-at-death and has no inheritance tax. Ireland, France, Germany, Japan tax inheritances but give heirs a market-value basis at death (no gains tax at death). Ireland does treat lifetime gifts as CGT disposals and credits the donor's CGT against the recipient's CAT on the same event; that is precedent for both steps on one transfer, and the model for our logged fallback (partial credit). Combined burden check: our ~53% on a gain-heavy single-heir estate vs. top inheritance rates of 55% Japan, 45% France (children), 40% UK (estate). High but in range.

**Intellectual lineage.** Henry Simons (*Personal Income Taxation*, 1938): gifts and bequests are income to the recipient, with no deduction for the donor. Canada's Carter Commission (1966, "a buck is a buck") recommended including gifts and inheritances in income; Canada declined and instead adopted deemed disposition at death in 1972. The Tax Refactor design is, in effect, both halves of the Carter/Canada story: Carter's recommendation (step 2) plus what Canada actually enacted (step 1). Verify Carter details against the report before citing.

**FAQ anchor ("no country does this").** (1) Each step closes a different hole: step 1 alone lets already-taxed fortunes pass untaxed; step 2 alone keeps step-up. (2) Combined rate is within the range peers charge. (3) Ireland already runs both steps on lifetime gifts, with a credit.

### Schumer: "We will write a new tax code" (added 2026-12-08)
- [Bloomberg Government, Chris Cioffi, 2026-12-07](https://news.bgov.com/bloomberg-government-news/schumer-vows-tax-rewrite-as-democrats-look-ahead-to-white-house) (paywalled; only the lede was readable). Senate floor, Mon Dec 7: "We will write a new tax code." Current one "riddled with special interest loopholes." Plan: spend "the next two years" on it with Senate Dems incl. Finance; aimed at full Democratic control in 2029.
- No specifics visible (rates, cap gains, step-up, estate, simplification). Need the Congressional Record text for 2026-12-07 or the democrats.senate.gov release.
- Read: a 2-year drafting window run through Senate Finance (Wyden expected chair) is the opening for LGF. Risk: "loopholes" framing means base-broadening and taxing billionaires, not simplicity; and a 2029 messaging document isn't a bill. Van Hollen (STEP Act, closest to LGF Rule 3) challenged Schumer for leader in Nov; check outcome.

## 2026-12-09 — Madoff (Bulwark podcast): drop borrowing-as-realization if death realizes

**Her claim (per Matt's summary of the episode; show page has no transcript):** with death as realization, a borrowing rule isn't worth its complexity. Rubric collapses to "tax when ownership changes."

**Where it fits:** same conclusion as the 2026-11-08 entry ("with death realization, the borrowing rule is a secondary leg"). Her rubric also matches the spec's existing trust principle ("if a transfer changes the tax owner of an asset, it is a realization event").

**Correction to the 11-08 note:** "loan interest roughly offsets the time-value gain" is wrong. Interest is the cost of leverage, not an offset to the tax benefit. The tax benefit is an interest-free loan of the deferred tax from Treasury. Zero-basis stock, 23.8%, 7% return, growth taxed at death: deferral cuts PV of tax on consumed gains by 37% (10 yr), 56% (20 yr), 66% (30 yr).

**Dependencies if borrowing is dropped:**
- `technical_spec.md` §368 reorg carve says it is safe "only because" the borrowing trigger fires. With death realization it is still safe (deferral only), but the text needs rewriting.
- Published revenue table: "Buy-borrow-die closure $25-50B" looks high vs. Yale BL ~$10B/yr for universal deemed realization in a step-up world. With death realization in place, the borrowing leg's incremental take is mostly timing.
- Open questions on measurement rule and primary residences (2026-07-23) go away.

**Claude recommendation (not decided):** adopt "change of tax owner" as the headline rubric. Keep borrowing as an optional backstop (debt-in-excess-of-basis, high threshold), framed as insurance on the death leg, which is the politically fragile one (1976, 2021).
