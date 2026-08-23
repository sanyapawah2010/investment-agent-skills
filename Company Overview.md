---
name: COMPANY OVERVIEW
description: Produce the firm's house-format written overview of a company — the single page a partner reads to understand the business, its thesis, how it is trading, and what to ask next. Runs in target mode (pre-investment) or position mode (a company already owned). Use to write, refresh, or update a company overview.
---

---

## Purpose

Produce the firm's house-format written overview of a company — the single page a partner reads to understand a business, its thesis, how it is actually trading, and what to ask about next. This is the working record that seeds the Notion company page, feeds the Affinity record, and is refreshed after every board pack or new data pack.

The overview runs in two modes on one section spine.

**Target mode** — a company the firm is researching or approaching, before any investment. Sections on thesis status, value creation tracking and board notes are thin or absent, because there is nothing yet to track against.

**Position mode** — a company the firm has invested in, or one in the founders' personal portfolio such as [Portfolio Company B] or [Portfolio Company A]. The full spine applies: the thesis is tracked plank by plank against what has actually happened, trading is reported against budget, and governance terms are recorded.

The overview is a working document, not a pitch. Its value is candour. A section that reports everything as going well is a section that has not been written properly.

---

## Trigger Prompt Examples

- "Write the company overview for [company]"
- "Draft an overview of [company] in our format"
- "Update the [company] overview with the July board pack"
- "Refresh the [Portfolio Company B] page"
- "Build the company page for [target]"
- "What does the latest board pack change in the overview"

---

## [Firm] Reference — read before every run

### Fund identity
The firm is a regulated principal investment platform and family office, founded by the founder (a background in private equity) and the co-founder. The firm makes direct control investments in healthcare and adjacent-services businesses with EBITDA of $[X]m–$[Y]m, sourced bilaterally, held indefinitely.

### The model
The firm is a permanent capital compounder — Berkshire, Constellation, Lifco, Danaher — not a fund cycling deals. Overviews are written for a reader who may still own this business in fifteen years. That changes the emphasis: durability of the moat, quality of the people, and whether the earnings are real matter more than whether this quarter beat budget. Report the quarter, but never let it dominate the page.

### Sectors
Tier 1: [Tier 1 sector A] ([score]/40), [Tier 1 sector B] ([score]/40). Tier 2: [Tier 2 sector], [Tier 2 sector], [Tier 2 sector], [Tier 2 sector], [Tier 2 sector]. [Tier 1 sector B] subsectors: [target subsectors].

### The six hallmarks
Recurring revenue · pricing power · high margins · low capital intensity · strong management · AI resilience. Where the overview has evidence on a hallmark, say so plainly. Where it does not, the gap is itself worth recording.

### The house style
Plain British English, never American. Active voice. Direct. No jargon without definition. The governing message goes in the opening sentence. Economist register: short paragraphs, no fluff. Titles are conclusions, not topics. Every data point sourced. Uncertainty flagged explicitly. All research lives in Notion, not a local folder.

---

## Inputs

| Input | Location | Mode |
|---|---|---|
| Notion company template ([Company] is the working example) | Notion companies database | Both |
| Existing overview, if one exists | Notion company page | Both |
| the national companies register record — number, registered office, ARD, filing status, directors, charges | Public register | Both |
| Company website, product and service material | Web | Both |
| Sector primer and market evidence | Notion sector database | Both |
| Relationship and interaction history | Affinity | Both |
| Data pack or information memorandum | SharePoint `Targets > [Company] > 01 CIM analysis` | Target |
| DD reports, where they exist | SharePoint `Targets > [Company] > 02–05` | Target |
| Board packs and monthly management accounts | SharePoint · board portal | Position |
| Investment paper or IC memo as approved | SharePoint `Targets > [Company] > 06 IC memo` | Position |
| Shareholders' Agreement and articles | SharePoint | Position |
| Financial model and budget | SharePoint `Targets > [Company] > 04 Valuation` | Position |

Always open the existing overview first. An overview is cumulative: the point of a refresh is to show what changed, not to rewrite history. When a status moves from "In process" to "Issue", that movement is the most interesting thing on the page.

---

## Method

### Step 1 — Establish the legal facts before anything else
Pull the registered identity from the national companies register, not from the company's own material: registered name and number, registered office, accounting reference date, the filing status of the most recent accounts and when the next set is due, incorporation date, and any charges. Getting these wrong undermines everything that follows, and they are the one part of the page a reader will assume is right without checking.

### Step 2 — Read every source before drafting a line
Where a board pack exists, read the whole pack, not the summary. The reconciliation flags this format is built to surface — a budget page that does not agree with its own table — only appear to someone who has read both.

### Step 3 — Draft to the spine
Nine sections, in this order, every time. Omit a section in target mode only when there is genuinely nothing to put in it; never reorder them.

Overview · Investment thesis · Business Model · Management · Financials & KPIs · Value Creation · AI · Risks · Board notes

### Step 4 — Assign a status to every thesis plank and every value creation lever
Use the controlled vocabulary below and nothing else. The discipline of a fixed vocabulary is what makes the page scannable and what makes deterioration visible between refreshes.

| Status | Meaning |
|---|---|
| **Proven** | Established beyond reasonable challenge. Evidence exists and has been seen. |
| **Achieved** | A specific milestone has been hit. Name the milestone and the date. |
| **In process** | Working, with evidence, but not yet established. Give the evidence and the number. |
| **Building** | Underway with early signal. Weaker than in process. |
| **Issue** | Not working. Name the problem and its size. Never soften this word. |
| **Unproven** | Asserted in the thesis but no delivery evidence exists yet. |
| **Too early** | Cannot yet be assessed. No work is possible on it. |

Every status except Proven, Achieved and Too early carries a next step. A next step is a specific action, not an intention: "convert [named account] RFPs (c.£450–500k)", not "improve market access performance".

### Step 5 — Interrogate the numbers, do not transcribe them
Every trading figure is reported against something — budget, prior period, prior year — and the variance is stated. A number without a comparator tells the reader nothing. Where performance was met only because of an offsetting item, say so: "absent unbudgeted contractor use and exceptionals, EBITDA budget would have been met despite the revenue miss" is worth more than either figure alone.

### Step 6 — Reconcile and flag
Where two sources disagree, or a document contradicts itself, record it in italics as a check at the end of the relevant section. Do not resolve it silently by picking one, and do not omit it because it is awkward. Competing interpretations are acknowledged, not hidden.

### Step 7 — Write the assessment paragraphs
Two sections demand an explicit judgement rather than a recital: the thesis status table and the AI section. Both must state the gap between what was claimed and what is evidenced. If the equity story said one thing in 2024 and the operating reality says another in 2026, that sentence is the most valuable one on the page.

---

## Section specification

### 1 · Overview
Opens with legal identity in a single dense paragraph: registered name and company number, registered office, accounting reference date, filing status and next due date, incorporation year, lead investor or ownership.

Then one paragraph on what the business actually is — the model, who it sells to, what it is biased towards. Distinguish the model from the conventional model in its sector where that is the point of the business.

Then the operating structure as bullets, each `**Name** — components`. Practices, divisions, sites, product lines, whichever applies.

Then the headline trading position in one or two sentences, with the most recent hard number and the milestone it represents.

### 2 · Investment thesis
One paragraph in the form: back [who, with what track record] to build [what] in [which market], scale to [what], and exit to [whom] at [what multiple].

Then `Core planks at investment ([month year])` as bullets — the market, the competitive gap, the model economics, the base and management cases with MOIC and IRR, and any structural option such as a roll-up.

Then the tracking table. In position mode this is the most important table on the page.

| Element | Status | Next step |
|---|---|---|
| The plank, as originally stated | Controlled vocabulary, with the evidence and the number | Specific action, or blank where Proven, Achieved or Too early |

In target mode the thesis is the firm's own draft thesis and the table is replaced by a short list of what would have to be true.

### 3 · Business Model
One lead sentence on how the business sells and delivers. Then bolded sub-elements, typically:

- **Revenue** — routes to market, contract types, channel partners named
- **Client segmentation** — tiers with counts and named anchor accounts, and the commercial thesis behind the segmentation
- **Cost model** — the primary margin driver, stated with its current number
- **Capital** — capex, fixed assets, working capital shape

### 4 · Management
Bullets, each `**Name — Role.**` followed by career history in descending relevance, with the outcomes that matter: revenue grown from and to, who the exit was to, prior institutional backers. Qualifications last and briefly.

Then material changes: departures, replacements, functions under review, hires with start dates. State a function under formal review plainly.

Then, in position mode, the managers party to the Shareholders' Agreement, listed in full.

### 5 · Financials & KPIs
Bolded period headers, most recent first, each a dense paragraph rather than a bullet list. Typically the latest month, the latest quarter, and year to date.

Each period paragraph carries: the headline movement with its comparator, performance against budget in both percentage and absolute terms, the two or three operating metrics that drive the business, and the profit outcome with the reason for any variance decomposed into its parts.

Then a forward budget versus forecast table by division, with a variance column and a bolded total row.

Then coverage: how much of the forward period is contracted, at what confidence levels, and where contracting is uneven by division.

Then **Commercial KPIs** as a paragraph: bookings on both ACV and TCV, movement against prior year and against target, pipeline movement, win rate with a caveat on the data set size, coverage ratio.

Then **KPI pool to track** as a bullet list — the standing metric set for this business, so that every refresh reports the same things and trends become visible.

Close with any italic reconciliation flag.

### 6 · Value Creation
A table on the same discipline as the thesis table.

| Lever | Status | Next step |
|---|---|---|
| The lever, named specifically | Controlled vocabulary, with the current position quantified | The specific next action, with the number attached where there is one |

Levers to consider: divisional profitability, recovery of an underperforming function, cross-sell and channel partnerships, landing large contracts, account expansion, M&A and acqui-hire, forecasting and reporting discipline. For M&A, name each target with heads, geography, turnover and EBITDA where known.

### 7 · AI
Three parts, in order.

First, what the AI proposition is and where it sits in the equity story — the claim, the use cases, the market sizing that was used to support it.

Second, the concrete capability steps taken to date. Acquisitions, hires, deployments, named.

Third, an explicit **Assessment:** paragraph. State whether the proposition is coherent, whether the timing is right, and — critically — whether there is evidence of AI actually winning or delivering work. Where there is a gap between the equity story and operating reality, name it as such and say why it matters. Close with the specific question to put to the board.

This section is mandatory for every the firm company. AI resilience is hallmark six and it is scored in the sector scorecard; an overview that omits it is incomplete.

### 8 · Risks
Bullets, each `**Risk name** — ` followed by the specifics. Every risk carries a number, a named account, or a named event. A risk stated in the abstract is not a risk, it is a category.

Cover as applicable: revenue and customer concentration with the outlier named, single-division dependence, underperforming functions, client-side cancellation risk with the specific losses and their causes, forecast reliability, competitive intensity and sales cycle, utilisation and margin, key person, finance function stability, cash trough against plan, and known account risks with renewal dates.

Where a loss was not the company's fault, say so — and then say why it still has to be modelled as base-rate attrition. That distinction is the analytical work.

### 9 · Board notes
Position mode only. The governance framework as recorded in the Shareholders' Agreement and articles:

- Board composition at investment, meeting frequency, notice requirements
- Fees: chair, NED, investor directors, management fees, and any waiver conditions
- Information rights: monthly, quarterly and annual reporting obligations with their deadlines
- Consent thresholds: what needs Investor Majority Consent, what needs Board Consent, and at what values
- Share option pool, capped at its stated number

---

## Output Format

### Primary — Notion company page
Created or updated in the Notion companies database from the house template. Every piece of research lives in Notion, not a local folder.

### Secondary — Word document
File name: `[Company]_Overview_YYYY-MM-DD.docx`
Save to: SharePoint `Targets > [Company] > 01 CIM analysis` for a target, or the portfolio company folder for a position.

Produced when the overview needs to travel — into a board pack, to an adviser, or as an input to an IC memo.

### Length
Target mode: two to three pages. Position mode: three to five pages. An overview longer than five pages has stopped being an overview.

### Number and date conventions
- `£250k`, `c.£1.5m`, `£21.1m` in prose. Full figures in tables: `£469,000`, `−£59,222`
- `c.` for circa. `−` for negative variances, not brackets, in variance columns
- Percentages to whole numbers unless precision matters: `58%`, `9–13% p.a.`
- Multiples as `8.1x MOIC`, `mid-teens EV/EBITDA`
- Dates as `30 September 2026`; periods as `June 2026`, `Q2 26`, `H1 26`, `FY25`
- Point-in-time claims dated: `as at July 2026`, `at 16 July`
- Ranges with an en dash: `£450–500k`, `20+ years`

### Formatting
- Section headings as `# Heading` at the same nine names every time
- Bold labels followed by an em dash for every sub-element and every risk
- Tables for all tracking and all forward financials. No numbers inside prose bullets in the tables' place
- Italic for reconciliation flags only. Nothing else is italicised
- Footer where the document travels: `Confidential | [Firm] | Company Overview | [Company] | [Date]`
- the firm palette where colour applies: navy `#17183A` · teal `#2B808B` · slate `#6A9BAF` · pink `#FFA1C8` · sand `#EADDD5`. Old Standard TT headings, Inter body

---

## Quality bar

There is no scoring file for this skill — an overview is not scored, it is either useful or it is not. Before the page is filed, it must pass all nine of these.

1. Every legal fact in the Overview section is from the national companies register, not the company's own material.
2. Every trading number has a comparator and a variance.
3. Every status uses the controlled vocabulary, and no status is softened. "Issue" appears where there is an issue.
4. Every status other than Proven, Achieved and Too early has a specific next step with a number or a name attached.
5. The AI section reaches an explicit assessment and names the gap between the story and the evidence.
6. Every risk carries a specific — a number, an account, or an event.
7. Every internal contradiction found in the sources is flagged in italics, not resolved silently.
8. The page states at least one thing the board or management should be asked.
9. A reader who has never heard of the company understands what it does by the end of the second paragraph.

---

## Governance

| Action | Tier |
|---|---|
| Reading the national companies register, the web, Notion, Affinity, board packs and data packs | Automatic |
| Drafting or updating the overview into a working copy | Automatic |
| Creating or updating the Notion company page | Gated — a person approves |
| Saving the Word version to SharePoint | Gated |
| Creating or updating the Affinity company record | Gated, and draft-only until Affinity write access is confirmed |
| Sharing the overview outside the firm | Human-only |
| Any contact with the company, its board or its advisers | Human-only |

Read-and-draft is the default. A scheduled refresh prepares the page; a person commits it.

---

## Constraints

- Source every data point. No unattributed claims. Where a figure is estimated, write `c.` or "we estimate" and say what it rests on.
- Where a figure is not available, write "not disclosed". Never estimate silently to complete a section.
- Never soften a status. If a practice is carrying the others, the others are an Issue and the page says so.
- Never omit a contradiction because it is awkward. The reconciliation flag is a feature of this format, not an exception to it.
- Do not write the overview as a pitch. It is read by people who already know the thesis and need to know what is actually happening.
- Distinguish clearly between what the record shows, what management has said, and what is the firm's inference. These are three different things and the page must not blur them.
- Do not make personal judgements about individuals without a factual basis. A function under review is a fact; a view on the person running it is not, unless it is evidenced.
- Every refresh states what changed since the last version. An overview that reads identically to its predecessor has not been updated, it has been reprinted.
- The AI section is mandatory. Where a company has no AI proposition at all, that is the assessment, and it is a finding against hallmark six.
- Do not carry over the example fund's framing. the example fund's structure and thresholds have no standing here.
