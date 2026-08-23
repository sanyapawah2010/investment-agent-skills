---
name: DealQualificationMemo
description: Build a Deal Qualification Memo (DQM) — a self-contained, IC-ready PowerPoint that qualifies a control target: the investment case, the business, the market, the returns from the LBO/valuation model, and the diligence status. Use when a live opportunity has cleared initial screening and needs a structured deck to take to the partners or the IC. Not for market sizing (Sector Research) or origination (Deal Sourcing).
---

## Purpose

Produce a Deal Qualification Memo for a control target: one deck that states the case, shows the numbers, and lets a partner decide whether the opportunity is worth the firm's scarce time. The DQM is the **investment deck** artefact in the firm deal lifecycle (Approach & Qualify → Due Diligence) — it sits above the two-page intro memo and below the final IC underwriting deck.

The reference is the private equity firm "DQM" format (a reference PE project), rebuilt in the firm's template. The reference original is Arial and gold; the firm's DQM keeps the **structure** — deal summary box, numbered investment agenda, base case and returns, sensitivity grids, diligence status, key concerns — and replaces the **style** with the firm's house rules in full.

A DQM synthesises work already done. The returns come from the populated LBO model; the earnings quality, revenue durability and cash conversion come from Financial DD; the team assessment comes from Management DD; the market comes from the sector primer. The DQM does not re-derive any of it. It never invents a number, and where a supporting workstream has not yet reported, the relevant page carries **"pending [workstream] — not yet diligenced"** rather than a placeholder figure.

---

## Trigger Prompt Examples

- "Build a DQM for [company]"
- "Create the deal qualification memo for [company]"
- "Turn the [company] LBO into an IC-ready deck"
- "Build the investment deck for [company] off the model and DD"
- "Replicate the reference DQM format for [company]"

---

## [Firm] Reference — read before every run

### Fund identity
The firm is a regulated principal investment platform and family office, founded by the founder (a background in private equity) and the co-founder. The firm invests its own capital, partnered selectively with long-term investors.

### The model
The firm is a permanent capital compounder — Berkshire, Constellation, Lifco, Danaher — not a private equity fund. This shapes every DQM:

1. **Underwrite to compounding, not an exit.** The base case holds indefinitely. Multiple expansion is never a return driver; the exit multiple on the returns page is at or below entry unless there is a stated, evidenced reason. Show the notional exit as a sanity check, labelled as such.
2. **Downside protection outranks upside.** Rule one is never lose money. The DQM shows the downside case and the permanent-impairment scenario before it shows the upside.
3. **Cash generation is the return.** Over an indefinite hold, cash conversion decides the outcome. State it against the [screen]% mandate screen on the returns page, every time.

### Mandate parameters
| Parameter | [Firm] |
|---|---|
| Investment type | Direct control only |
| Sectors — Tier 1 | [Tier 1 sector A] ([score]/40) · [Tier 1 sector B] ([score]/40) |
| Sectors — Tier 2 | [Tier 2 sector] · [Tier 2 sector] · [Tier 2 sector] · [Tier 2 sector] · [Tier 2 sector] |
| EBITDA range | $[X]m–$[Y]m; £[X]m–£[Y]m active band |
| Geography | [primary geography] · [secondary geographies] |
| Process | Bilateral only. One live transaction at a time. |
| Hold | Indefinite. Exit optionality required, an exit plan is not. |
| Return target | [target]% real on direct control |
| Cash conversion screen | Above [screen]% |
| Leverage | Targeted. Entry net debt / EBITDA above [max]x is a Financial DD Critical flag |

### The six hallmarks and five moats
Every DQM tests the target against the six hallmarks — recurring revenue, pricing power, high margins, low capital intensity, strong management, AI resilience — and names which of the five moats it carries: network effects, switching costs, cost advantages, intangible assets, efficient scale. A target with no identifiable moat does not get a DQM.

### The value-creation formula
Growth + Operating Leverage + Financial Leverage. The returns page decomposes the base case into these three. Depth beats breadth: name the **one** primary VCP lever, do not list eight.

---

## Inputs

| Input | Location | Feeds |
|---|---|---|
| Populated LBO model (working copy) | SharePoint `Targets > [Company] > 04 Valuation` | Base case & returns, S&U, sensitivity, financing |
| Valuation / comps / precedents sheet | SharePoint `Targets > [Company] > 04 Valuation` | Valuation page, intrinsic-value anchor |
| DQM `inputs.json` | drafted per the companion schema (`DQM_INPUT_SCHEMA.md`) | Narrative blocks, thesis, concerns |
| Data pack / CIM / teaser | SharePoint `Targets > [Company] > 01 CIM analysis` | Company overview, portfolio, footprint |
| Financial DD report + red-flag register | SharePoint `Targets > [Company] > 03 Financial DD` | Earnings quality, cash conversion, concerns |
| Management DD report | SharePoint `Targets > [Company] > 05 Management DD` | Team page, key-person risk |
| Commercial DD findings | SharePoint `Targets > [Company] > 02 Commercial DD` | Market, customers, moat |
| Sector primer + valuation benchmarks | Notion sector database | Market page, comparable multiples |
| the firm brand + template | SharePoint template library · `firm_logo.svg` | Every slide |

**Read the LBO model first.** Every financial figure on the returns, valuation and financing pages is pulled from it — the DQM presents the model, it does not rebuild it. If the model is not yet populated, run `firm-lbo --scope lbo` against the `inputs.json` (see the companion schema and the LBO skill) before building the deck.

---

## Method — slide by slide

The DQM has a fixed spine of 14 slides. Add company-specific slides where the case needs them (a pipeline slide for a specialty [Tier 1 sector B] platform, a site-network map for a clinical [subsector]), but never drop a spine slide — replace it with "pending" if the workstream has not reported.

Each content slide carries **one governing message** as its subtitle: a complete sentence with a verb and a claim someone could disagree with. A reader scanning only the subtitles, top to bottom, must follow the whole case.

| # | Slide | Governing content | Source |
|---|---|---|---|
| 1 | **Deal summary** | The signature two-column data box. Left: company, sector, location/owner, sell-side/intermediary, process, sponsor route, the firm team. Right: enterprise value, the firm equity, EV/LTM EBITDA, EV/NTM EBITDA, EV/EBITDA−capex, revenue/EBITDA with margin, entry leverage. Title banner: project name + "DQM". | LBO model + `target` block |
| 2 | **Investment agenda** | The thesis as 6–9 numbered governing statements, reference-style. Points 1–3 the opportunity (sector, scarcity, quality); 4–6 the VCP and moat; 7 the return (state base-case MoM and IRR); 8–9 upside and the one thing that has to be true. | `inputs.json.agenda` |
| 3 | **Company overview** | What the business does, where, how it makes money, headline scale. A revenue-progression bar chart and a one-line "why it exists". | CIM / teaser |
| 4 | **Market & sector context** | The niche, its growth rate (sourced, bottom-up preferred), fragmentation, and where the firm's thesis sits. Tie to the sector primer score. | Sector primer |
| 5 | **Business model & moat** | The six-hallmark scorecard (supported / partial / not supported, one line each) and the named moat with its evidence. | Commercial DD + FDD |
| 6 | **Financial track record** | Three-year revenue, EBITDA, margin and cash conversion. All figures in a table; a margin/conversion trend chart. State the [screen]% screen. | Financial DD |
| 7 | **Value creation plan** | The one primary lever, then the supporting levers. Decompose forecast growth into volume / price / mix / M&A. Depth beats breadth. | `inputs.json.vcp` + plan |
| 8 | **Base case & returns** | The reference returns page: Sources & Uses (%, currency, x EBITDA), full base-case P&L and cash flow to debt paydown across the hold, MoM and IRR, and the two sensitivity grids (MoM and IRR: exit multiple × entry EV or entry multiple). | LBO model |
| 9 | **Valuation & intrinsic value** | Entry EV and multiple; comparable transactions and trading comps with dates and multiples; the DCF / owner-earnings anchor; and the explicit statement of whether entry sits at, below or above intrinsic value. | Valuation sheet |
| 10 | **Fan of outcomes** | Downside / base / upside MoM and IRR, and the permanent-impairment scenario. Downside before upside. | LBO cases |
| 11 | **Financing** | Structure, opening leverage, ratchet, covenant headroom, debt service in the downside case. | LBO financing block |
| 12 | **Diligence status** | A RAG table: each workstream (commercial, financial, management, legal, regulatory, tax), status, headline finding, open items. | DD reports |
| 13 | **Key concerns** | Every material concern, its severity, and what would resolve it. Any Financial DD Critical flag or Management DD integrity flag is reproduced here verbatim and drives the recommendation. | Red-flag registers |
| 14 | **Recommendation** | Proceed / Conditional / Hold, in the opening line. The conditions, the ask of the IC, and the next diligence step. The recommendation is inherited from the DD gates, never softened. | FDD + MDD gates |

### The hard gate carries through
The DQM does not invent a recommendation. If Financial DD carries an unresolved Critical flag, or Management DD an integrity flag, the DQM leads **HOLD — PENDING RESOLUTION** on slide 1 and slide 14, names the flag, and states what resolves it. A strong base-case return does not neutralise it.

---

## Build mechanics (PowerPoint)

Produce the deck with `pptxgenjs`. Follow the firm's template exactly.

- **Canvas:** `pres.defineLayout` / `pres.layout` = 13.33" × 7.5" (`LAYOUT_WIDE`).
- **Palette (exact hex, no `#`):** navy `17183A` (dark slides, dividers, headers) · teal `2B808B` (chips, accents, chart series 1) · rose `FFA1C8` (emphasis only, sparingly) · slate `6A9BAF` (series 2) · deep green `003D2B` (alt header) · sand `EADDD5` (soft fill) · off-white `FEFFFF` · near-black `272727` (body on light).
- **Fonts:** headings Old Standard TT, body Inter. Set them by name; if the renderer lacks them it falls back — note the fallback in the covering message rather than silently swapping to a different family.
- **Logo:** `firm_logo.svg`, top-left on content slides, centred on the cover. The teal wordmark on light, white on navy. The mark cannot be reconstructed from text — if the SVG is not attached to the project, leave the wordmark as a clean teal text placeholder and flag that the real mark must be dropped in.
- **Dividers:** navy background, numbered teal chip, section title in Old Standard TT.
- **Content slides:** light background, teal "SECTION N · TITLE" eyebrow, rounded cards, footer `firm.example` + page number.
- **Charts:** tables and bar / stacked-bar only. **Never a pie or donut** — this is a firm rule. Prefer a clean table over a chart where the table reads better. Wireframe style, data labels on, minimal legend and gridlines, labelled directly. Every chart carries a source line.
- **Numbers:** £2.5m not £2,500,000; currency labelled every figure (£, $, €, AED); multiples 0.0x; dates "7 July 2026" in prose, ISO in file names.
- **Every data point sourced.** A source line on every table and chart. Estimates flagged "we estimate" / "c.£x". No unattributed statistics anywhere.

After `writeFile`, run `validate.py`, then convert to images and inspect every slide for overflow, overlap and the returns tables fitting their cards.

---

## Output Format

### File — DQM deck (PowerPoint)
File name: `[Company] – DQM – YYYY-MM-DD.pptx` (en-dash separators, per the firm's naming)
Save to: SharePoint `Targets > [Company] > 06 IC materials`

The working deck and thesis live in Notion; the fixed DQM file of record is filed in SharePoint. Notion holds the thinking, SharePoint holds the document.

### Style
- Governing-message structure throughout; the recommendation and the base-case return appear on slide 1.
- Plain British English, Economist register, conclusions not topics in every subtitle.
- Footer on every content slide: `Confidential · [Firm] · DQM · [Company] · [Date]` and the page number.
- Critical flags in rose or red; the recommendation stated plainly, never hedged.

---

## Governance

| Action | Tier |
|---|---|
| Reading the model, DD reports, CIM, sector primer | Automatic |
| Building the deck into a working copy | Automatic — working copy only |
| Saving the DQM to SharePoint | Gated — a person approves |
| Creating / updating the Notion company page | Gated |
| Updating the Affinity record | Gated, draft-only until Affinity write access is confirmed |
| Overwriting the master model | Never automated |
| Circulating the DQM outside the firm | Human-only |

Run an independent checker pass on the finished deck as a separate session — a model cannot reliably QA its own output, and the returns tables in particular repay a second pair of eyes.

---

## Constraints

- Every financial figure comes from the LBO model or the DD reports. Nothing is invented, smoothed or re-derived on the slide.
- The DQM presents the model; it never rebuilds it. If the model and a DD report disagree, **flag the divergence on the slide** — do not silently pick one (house rule: flag, don't correct).
- The hard gate overrides everything. No Proceed with an unresolved Critical or integrity flag.
- Never model multiple expansion as a return driver. Exit multiple ≤ entry unless stated and evidenced.
- No pie or donut charts, ever. Composition goes in a stacked bar, a 100% stacked bar, or a table.
- State cash conversion against the [screen]% screen on the returns page, pass or fail, every time.
- Where a workstream has not reported, the slide says "pending [workstream]" — never a placeholder number.
- firm template, palette and fonts only. If the renderer cannot produce Old Standard TT / Inter or the logo SVG is absent, note it rather than substituting silently.
- Do not carry over the reference original's Arial/gold styling, its 218-page appendix depth, or any reference-specific thresholds. The DQM here is the firm's summary artefact, not a fund IC pack.
