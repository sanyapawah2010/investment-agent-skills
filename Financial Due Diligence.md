---
name: FinancialDD
description: Run financial due diligence on a control target: quality of earnings, revenue durability, cash conversion, leverage, scenarios, and whether the price sits at or below intrinsic value. Produces a scored Word report with a hard gate — any Critical flag forces HOLD. Use to analyse a target's accounts or test its earnings.
---

---

## Purpose

Run Financial Due Diligence on a control target. Establish what the business actually earns, how much of that earning converts to cash, whether the earnings base is durable over a decade, and whether the price on the table sits at or below intrinsic value. Produce a Financial DD report as a Word document with a scored recommendation and a hard gate: any Critical flag forces **HOLD — PENDING RESOLUTION** regardless of score.

The firm's targets are lower-middle-market, frequently founder-owned, and often lightly audited. The central risk is therefore not a mis-modelled forecast — it is that reported EBITDA is not real. Quality of earnings, add-back integrity and cash conversion carry more weight here than in a large-cap process, and the skill is built around them.

Where external FDD vendors are engaged, this skill runs an independent view alongside them and folds their findings in. It does not replace them.

---

## Trigger Prompt Examples

- "Run financial DD on [company]"
- "Analyse the [company] accounts"
- "Test the add-backs in the [company] EBITDA bridge"
- "Build the downside case for [company]"
- "What is the quality of earnings here"
- "Does [company] clear our cash conversion screen"

---

## [Firm] Reference — read before every run

### Fund identity
The firm is a regulated principal investment platform and family office, founded by the founder (a background in private equity) and the co-founder. The firm invests its own capital, partnered selectively with long-term investors.

### The model
The firm is a permanent capital compounder, not a private equity fund — the reference models are Berkshire Hathaway, Constellation Software, Lifco and Danaher. There is no fund life and no assumed exit. This has three consequences for financial diligence:

1. **Underwrite to compounding, not to an exit multiple.** The base case is holding indefinitely. Multiple expansion is not a return driver and must never be modelled as one.
2. **Downside protection outranks upside.** Rule one: never lose money. Permanent impairment risk is assessed before return potential, not after.
3. **Cash generation is the return.** Over an indefinite hold, cash conversion and reinvestment economics determine the outcome. A business with high reported EBITDA and poor conversion fails the model however good the multiple looks.

### Mandate parameters
| Parameter | [Firm] |
|---|---|
| Investment type | Direct control only |
| Sectors | Tier 1: [Tier 1 sector A], [Tier 1 sector B]. Tier 2: [Tier 2 sector], [Tier 2 sector], [Tier 2 sector], [Tier 2 sector], [Tier 2 sector] |
| EBITDA range | $[X]m–$[Y]m; £[X]m–£[Y]m active sourcing band |
| Geography | [primary geography] · [secondary geographies] |
| Return target | [target]% real returns on direct control investments |
| Portfolio target | [portfolio target]% net annualised real returns over a full market cycle |
| Cash conversion screen | Above [screen]% |
| Leverage | Used in a targeted way. Never at a level that places the family's financial independence at risk |
| Illiquidity ceiling | Illiquid assets never above [cap]% of total assets (principle 11) |

### The six hallmarks
Recurring revenue · pricing power · high margins · low capital intensity · strong management · AI resilience. Financial DD evidences four of these directly and must state whether each is supported by the numbers.

### The twelve investment principles
Think in decades, not quarters · buy businesses, not stock tickers · quality over cheapness · concentrate when conviction is high · maintain a liquidity sleeve at all times · avoid complexity · use leverage in a targeted way · protect reputation at all costs · partner with exceptional people · never compromise on integrity · never commit more than [cap]% of assets to illiquid assets · focus on control positions when deploying direct capital.

---

## Inputs

| Input | Location |
|---|---|
| Data pack / information memorandum | SharePoint `Targets > [Company] > 01 CIM analysis` |
| Statutory and management accounts | SharePoint `Targets > [Company] > 03 Financial DD` |
| Populated LBO model (working copy) | SharePoint `Targets > [Company] > 04 Valuation` |
| Valuation and comparables sheet | SharePoint `Targets > [Company] > 04 Valuation` |
| Vendor FDD deliverable, where engaged | SharePoint `Targets > [Company] > 03 Financial DD` |
| Commercial DD findings | SharePoint `Targets > [Company] > 02 Commercial DD` |
| Sector primer and valuation benchmarks | Notion sector database |
| Scoring file | `Firm_Financial_DD_SCORING_CRITERIA.xlsx` |

All figures are pulled from the model and the accounts. Figures are never invented, and a working copy is populated rather than the master model overwritten.

---

## Method

### 1. Quality of earnings — do this first
In a founder-owned lower-middle-market business this is the analysis that decides the deal. Build the reported-to-adjusted EBITDA bridge line by line and interrogate every step.

| Test | What to establish |
|---|---|
| Add-back inventory | Every adjustment, its value, its basis, and whether it is genuinely non-recurring |
| Owner remuneration normalisation | Actual owner cost versus a market-rate replacement; is the adjustment defensible |
| Related-party transactions | Property leases, service contracts, connected suppliers — at market rates or not |
| Non-recurring claims that recur | Adjustments appearing in two or more consecutive years are recurring costs, not add-backs |
| Capitalisation policy | Costs capitalised that peers expense; changes in policy across the period |
| Revenue recognition | Timing, cut-off, percentage-of-completion, up-front fees, and any policy change |
| Accounting basis | Audited, reviewed or unaudited; who prepared it; any qualification or emphasis of matter |
| Pro-forma and run-rate adjustments | Annualised part-year contributions, unbanked synergies, "run-rate" savings not yet realised |

State add-backs as a percentage of reported EBITDA. Above 15% requires specific justification per item; above 25% is a Critical flag.

### 2. Revenue durability
Not SaaS NRR — these are services and platform businesses. Assess what actually repeats.

- Repeat and contracted revenue as a share of total, and the basis on which it repeats (framework agreement, retainer, preferred supplier, recall cycle, regulatory requirement, habit)
- Customer retention and revenue retention over three years, by value and by count
- Order book, backlog and forward visibility, with the conversion rate of backlog to revenue
- Customer concentration: top 1, top 5, top 10 as a share of revenue, and contract length on each
- Payer and channel mix: private, insured, employer-pay, public. single-payer exposure stated explicitly
- Pricing history: has the business raised prices through the inflation cycle and held them? This is the pricing-power evidence and it belongs in the numbers, not in the commercial narrative
- Revenue growth decomposed into volume, price, mix and acquisition

### 3. Margin and cost structure
- Gross and EBITDA margin over three years, and the direction
- Margin bridge: organic versus acquired contribution
- Operating leverage: does EBITDA grow faster than revenue, and at what incremental margin
- Cost base composition, with labour cost inflation and talent scarcity called out — these are named sector thesis killers
- Fixed versus variable split, and what happens to margin on a 15% revenue decline

### 4. Cash conversion — the mandated screen
- Cash conversion, defined as (EBITDA − capex − change in net working capital) ÷ EBITDA, for each of the last three years
- Test against the [screen]% mandate screen and state pass or fail plainly
- Capex split into maintenance and growth, with maintenance capex as a share of revenue
- Working capital: debtor days, creditor days, stock days, the trend in each, and whether working capital has been stretched to flatter cash
- Seasonality and intra-year working capital swing, which sets the facility size
- Any material one-off cash outflows: litigation, dilapidations, deferred consideration, pension

### 5. Balance sheet, leverage and debt capacity
- Existing debt, charges, guarantees, and any off-balance-sheet obligations including operating leases
- Proposed entry leverage as net debt / adjusted EBITDA
- Debt service in the downside case: interest cover, and free cash flow after debt service in each of the first three years
- Covenant headroom against the downside case
- Deferred consideration and earn-out obligations
- Confirm the equity cheque against the 50% illiquid-asset ceiling and the liquidity sleeve

### 6. Scenario analysis
Three cases, two years forward, pulled from the model's assumptions sheet. Do not create new figures.

| Case | Construction |
|---|---|
| Downside | Sector thesis killers applied: reimbursement or pricing compression, AI substitution of the core service, customer or payer mix deterioration, labour cost inflation ahead of price. Revenue and margin at the low end |
| Base | Management case with a haircut, evidenced against the last three years of delivery against budget |
| Upside | High end of the assumptions sheet, including realistic bolt-on contribution at stated multiples |

Every case must show revenue, adjusted EBITDA, cash conversion, free cash flow after debt service, and closing net debt.

### 7. Valuation and intrinsic value
This is the firm's distinctive discipline and it is not optional.

- Entry EV and entry EV/EBITDA on adjusted earnings
- Comparable transactions in the subsector with dates, sizes and multiples
- A DCF or owner-earnings sense-check on the base case
- An explicit statement of assessed intrinsic value, and whether the entry price sits at, below or above it
- Sensitivity: at what entry multiple does the deal stop clearing 15% real

Quality over cheapness is a principle, not a licence. A great business at a price above intrinsic value is still a Critical flag.

### 8. Returns
- Base case real IRR over a ten-year hold, with no multiple expansion assumed
- Contribution decomposed into growth, operating leverage and financial leverage — the firm's formula
- Reinvestment economics: incremental ROIC on bolt-ons and on organic capex
- Downside case real IRR, and the permanent impairment scenario: what the firm loses if the thesis is wrong
- Sensitivity to a 10x versus 8x notional exit as a sanity check only, never as a return driver

---

## Scoring

Reference file: `Firm_Financial_DD_SCORING_CRITERIA.xlsx`

Eleven weighted criteria, each 1–5, weighted to a maximum of 100.

| Group | Criteria | Group weight |
|---|---|---|
| Earnings quality | Revenue durability and retention · Customer concentration · Quality of earnings and add-back integrity | 30% |
| Margin and cash | EBITDA margin level and trend · Cash conversion · Capital intensity and ROIC | 30% |
| Balance sheet | Entry leverage · Downside debt service and covenant headroom · Working capital quality | 22% |
| Valuation and returns | Entry price versus intrinsic value · Base case real return | 18% |

| Band | Interpretation |
|---|---|
| 80–100 | Strong proceed. High conviction on the financial position. |
| 65–79 | Conditional proceed. Proceed with the identified conditions resolved before approval. |
| Below 65 | Do not proceed without materially new information. |

---

## Hard Gate — Critical flags

If any of the following is present, the report must lead with **HOLD — PENDING RESOLUTION**, name the flag, and state what would resolve it. A high score does not neutralise a Critical flag.

| Critical flag | Threshold | Basis |
|---|---|---|
| Cash conversion | Below 50% in the most recent year | Mandated screen is [screen]% |
| Add-back integrity | Add-backs above 25% of reported EBITDA, or any material add-back without evidence | Earnings base not established |
| Accounting basis | No audited or independently reviewed accounts, or records that cannot be diligenced | Principle 6 — avoid complexity |
| Entry leverage | Net debt / adjusted EBITDA above [max]x at entry | Capital preservation; targeted use of leverage |
| Downside debt service | Free cash flow insufficient to service debt in any of the first three years, or covenant breach in the downside case | Never place financial independence at risk |
| Entry price | Entry price above assessed intrinsic value | Intrinsic value discipline |
| Base case return | Base case real IRR below 12% against a 15% target | Fails the mandate |
| Revenue decline | Revenue declining year on year in any of the last three years without a resolved explanation | Durability not established |
| Customer concentration | A single customer above 25% of revenue | Concentration risk in a permanent hold |
| Related-party exposure | Material related-party arrangements that cannot be normalised or unwound at completion | Earnings base not established |
| Portfolio limit | The equity cheque would take illiquid assets above [cap]% of total assets | Principle 11 |

---

## Output Format

### Financial DD Report (Word document)
File name: `[Company]_Financial_DD_YYYY-MM-DD.docx`
Save to: SharePoint `Targets > [Company] > 03 Financial DD`

Draft in document form. Claude is comparatively weak at producing polished PowerPoint — if a client-grade deck is required, the final slides are produced separately in the firm's template.

| Section | Content |
|---|---|
| 1 | Governing message and recommendation — Proceed / Conditional / Hold, the score, and the finding in the opening sentence |
| 2 | Executive summary — five findings, each one sentence with the number that supports it |
| 3 | Quality of earnings — reported to adjusted EBITDA bridge, every add-back with its basis and verdict |
| 4 | Revenue durability — repeat revenue, retention, concentration, payer mix, pricing history |
| 5 | Margin and cost structure — three-year trend, operating leverage, cost base risks |
| 6 | Cash conversion — three-year table against the [screen]% screen, capex split, working capital |
| 7 | Balance sheet and leverage — debt, entry leverage, covenant headroom, downside debt service |
| 8 | Scenario analysis — downside / base / upside table, two years forward |
| 9 | Valuation and intrinsic value — comparables, DCF sense-check, entry versus intrinsic value |
| 10 | Returns — base and downside real IRR, growth / operating leverage / financial leverage decomposition, reinvestment economics |
| 11 | Red flag register — every flag, severity, status, and what resolves it |
| 12 | Financial DD scorecard — the eleven criteria, scores, weighted total, band |
| 13 | Questions for management — financial items requiring confirmation, in priority order |
| 14 | Sources and basis of preparation — what was reviewed, what was unavailable, what remains unverified |

### Style
- Plain British English. Active voice. No jargon without definition. Economist register: short paragraphs, no filler.
- Section headings are conclusions, not topics: "Cash conversion has fallen 14 points in two years", not "Cash conversion".
- Every number sourced. £2.5m, not £2,500,000. Dates as 7 July 2026.
- All financial data in tables. No numbers inside prose bullets.
- Uncertainty flagged explicitly: "we estimate", "c.£x", "not disclosed".
- Critical flags in red. Recommendation stated plainly, never hedged.
- Footer: `Confidential | [Firm] | Financial DD | [Company] | [Date]`
- the firm palette where colour is used: navy `#17183A` · teal `#2B808B` · slate `#6A9BAF` · pink `#FFA1C8` · sand `#EADDD5`. Old Standard TT for headings, Inter for body.

---

## Governance

| Action | Tier |
|---|---|
| Reading the data pack, accounts, vendor deliverables and model | Automatic |
| Populating a working copy of the LBO and comps templates | Automatic — working copy only |
| Analysis, scoring and drafting the report | Automatic |
| Saving the report to SharePoint | Gated |
| Updating the Notion company page | Gated |
| Updating the Affinity record | Gated, draft-only until Affinity write access is confirmed |
| Overwriting the master model | Never automated |
| Any communication with the target, its advisers or lenders | Human-only |

Run an independent checker pass on the completed report as a separate session. A model cannot reliably judge its own output, and every agent inside one workflow shares the model.

---

## Constraints

- Every figure comes from the accounts or the model. Nothing is invented, smoothed or adjusted without the basis stated.
- Where a metric cannot be calculated, write "insufficient data — management confirmation required". Never estimate to fill a gap.
- The hard gate overrides the score. Never present a Proceed recommendation with an unresolved Critical flag.
- Do not model multiple expansion as a return driver. The firm holds indefinitely.
- Do not carry over the example fund's thresholds — the example fund's healthcare-IT parameters are placeholders and have no standing here.
- State cash conversion against the [screen]% screen explicitly in the executive summary, pass or fail, every time.
- Where a vendor FDD has been engaged, reconcile against it and explain any divergence rather than silently adopting either view.
- Competing interpretations are acknowledged, not hidden.
- Deadlines are commitments. If the report will be late, say so early.
