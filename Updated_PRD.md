# PayClarity — AI Pay Transparency Copilot for HR Teams
**Portfolio project — Product Requirements Document (Complete Draft, v1.1)**

**Positioning:** Not a "pay equity checker" (a feature). A copilot that walks HR through the *entire* Pay Transparency Directive workflow — import, detect, explain, flag for human review, draft documentation, report, and maintain an audit trail. This is a workflow platform story, not a dashboard story.

---

## 1. Problem Statement

HR and People Ops teams in EU companies (100+ employees) face two simultaneous pressures:

- **Regulatory:** The EU Pay Transparency Directive (2023/970) requires gender pay gap reporting. Where a gap of 5%+ in any job category can't be objectively justified, and isn't corrected within 6 months, employers must run a joint pay assessment with employee representatives.
- **Trust erosion:** There's a documented 31-point gap between how fair HR believes pay is (74.8%) and how fair they believe employees perceive it to be (44%) — largely because 22% of organizations lack job leveling, making pay differences impossible to explain.

Most mid-market HR teams (100–1,000 employees) have compensation *data* but lack:
- A fast way to **detect** which pay gaps are statistically meaningful vs. noise
- A way to **generate a defensible, plain-language explanation** for each gap that would hold up to an employee, works council, or regulator
- Tooling that's **affordable and fast to adopt** — existing solutions (Syndio, Trusaic, Payscale) are enterprise audit platforms, not lightweight team tools

**Working problem statement:**
> Mid-market HR teams in the EU can see that pay gaps exist in their data, but they lack an affordable, fast way to determine which gaps are objectively justified and generate documentation that would satisfy an employee, works council, or regulator.

---

## 2. Why Now (Market Signal)

- The EU transposition deadline (7 June 2026) has passed; only a handful of states (Slovakia, Italy, Lithuania, Malta) met it. Germany, Netherlands, and France have missed it. Sweden has paused implementation and called for renegotiation. Netherlands/Denmark are targeting January 2027.
- The European Commission has refused to extend the deadline — employers can't simply wait for local law to finalize.
- Employers with 250+ staff must report annually from 2027 using 2026 pay data — data prep needs to start now, regardless of national timeline delays.
- AI adoption in HR is concentrated in recruiting (54%); compensation & benefits AI adoption is only 22% — a clear white space.

---

## 3. Target Customer (Single ICP)

**Primary persona — "Anna," HR Manager / Head of People at a 200–1,000 employee B2B SaaS company in Germany or the Netherlands**
- Owns comp & benefits alongside broader HR responsibilities; no dedicated comp analyst
- Uses a modern-ish HRIS (Personio, HiBob) + spreadsheets; no pay equity tooling
- Enough headcount to genuinely care about reporting thresholds, but not enough process maturity to have solved this already
- Realistic buying process (not enterprise procurement); anxious about works council questions

**What Anna is actually thinking (grounded in practitioner research, not guesses):**
- *"I've never had to build proof that our pay is fair before — I just knew it probably was."* The burden of proof used to sit with the employee; now it sits with the employer.
- *"What even counts as the 'same' job?"* A genuine judgment call, not a spreadsheet formula.
- *"I'm already stretched across five things — this can't become a full-time project."*
- *"I want zero gaps, not just 'legally under 5%.'"*

**Why one persona, not two:** designing for two customer types at MVP stage signals an undecided ICP. A larger-enterprise persona ("Lars," dedicated People Ops lead, payroll integrations, multi-stakeholder buying) is a real segment, but it's a Phase 2 expansion — not the wedge.

---

## 4. MVP Scope Boundaries

**In scope:**
- Upload anonymized/synthetic employee compensation data (CSV), editable before use
- Country-aware setup for 5 target markets (Germany, Netherlands, Sweden, Denmark, Finland)
- AI-assisted job categorization using the EU's own 4-factor framework
- Pay gap detection (company-wide + per job category), mean/median/quartile views
- AI-drafted, objective-factors-only explanations for flagged gaps, with confidence tags
- A compiled report with a transparent Compliance Readiness Score and audit trail

**Explicitly out of scope (a feature, not a gap):**
- ❌ Payroll system integrations — adds scope with no portfolio-narrative value at this stage
- ❌ Country-by-country legal compliance calculation — implementation is fragmented and shifting across all 27 states; claiming precision here would be dishonest *(see Section 12 for the scoped, non-calculation version of this idea being considered for V1.5)*
- ❌ Legal determination of whether a gap is lawful — always a human/legal-counsel decision
- ❌ Automatic salary adjustment recommendations — too much liability, too little trust-earning value at MVP stage
- ❌ Multi-country reporting in a single run — one country per report for the MVP

This boundary is the strongest product-judgment signal in the project: deliberate reduction of AI overreach and legal risk, not a resourcing shortcut.

---

## 5. Full Workflow Overview

1. Country & currency setup
2. Upload salary data *(own file, or "try with sample data")*
3. Review & edit data *(new explicit checkpoint before AI touches anything)*
4. AI groups job categories
5. Calculate pay gaps
6. AI drafts explanations
7. Compile report & readiness score

---

## 6. Detailed Step-by-Step Spec

### Step 1 — Country & currency setup
- Anna selects one of 5 countries: Germany, Netherlands, Sweden, Denmark, Finland.
- This single choice sets, for the rest of the session:
  - **Currency**: EUR (Germany, Netherlands, Finland), SEK (Sweden), DKK (Denmark) — prevents meaningless gap math from mixed currencies.
  - **Employee representative body terminology**, used later in the report:
    - Germany → **Betriebsrat** (statutory, employee-only works council)
    - Netherlands → **Ondernemingsraad (OR)** — same structure, different name
    - Sweden → **trade union representative under the Co-Determination Act** (Sweden has no separate works council; representation runs directly through unions)
    - Denmark / Finland → generic "employee representative body" (kept generic rather than asserting an unverified specific term — representation there also runs mainly through unions/collective agreements)
  - **National context note**: e.g. Germany already has a pre-existing Entgelttransparenzgesetz (Transparency in Wage Structures Act) with its own thresholds (200 employees for individual right-to-information, 500 for a management-report-linked pay report), layered on top of the new EU-wide thresholds.
- **Edge case:** multi-country companies run one report per country in the MVP — an explicit, honest scope limit.

### Step 2 — Upload salary data

**Two paths into this step:**
- **Upload Your Own File** — the field structure below
- **Try with Sample Data** — loads a pre-built, realistic synthetic dataset instantly (a fictional "NordTech GmbH," ~150 employees, Germany) and skips straight to Step 3. This removes all friction for a portfolio visitor who just wants to see the product work.

**Landing page / copilot messaging:** rather than a splash screen with two buttons, the persistent copilot greeting itself offers this conversationally — e.g. *"Upload your own compensation data, or just say 'use sample data' and I'll load a realistic example so you can see the whole workflow right away."* This keeps the entry point feeling like part of the copilot experience, not a separate form.

**Why the sample dataset has to be deliberately designed, not just generic filler:** it should demonstrate every feature — a data quality issue for the quality check to catch, a job group with a clean tenure-based explanation, at least one gap the AI honestly flags as "no objective explanation found," and one group too small to calculate. A clean, gap-free sample would make the product look like it does nothing.

**Credibility guardrail:** the sample data path carries a visible label — *"Demo data — not a real company"* — so it's never ambiguous to a visitor what's real vs. illustrative.

**Edge case:** the sample dataset is fixed to Germany. If Anna selected a different country in Step 1, show a small note — *"Sample data is illustrated using Germany; switch to Germany above for fully matching terminology"* — rather than silently mismatching the country label and the underlying data.

**Required fields:**
- Employee ID (anonymized, never a real name)
- Job Title
- Department
- Job Level / Grade
- Gender
- Annual Base Salary
- Bonus / Variable Pay
- FTE % (full-time equivalent)
- Hire Date (or tenure in years)

**Recommended fields** (map to the EU's own 4 job-evaluation factors — see Step 4):
- Years of relevant experience before joining
- Certifications / qualifications → *skills* factor
- Management responsibility / team size → *responsibility* factor
- Working conditions notes (shift work, travel, hazard exposure) → *working conditions* factor

**Auto-filled, not uploaded:** Currency and Country, carried over from Step 1.

**Custom columns:**
- Anna can add any column not in the template (e.g. "Performance rating," "Cost center")
- Each custom column has a toggle: *"Should the AI consider this when grouping jobs?"* (on by default) — keeps AI reasoning traceable rather than hidden

**Processing:**
- Data quality check runs immediately: missing fields, 0% FTE (divide-by-zero risk), etc.
- **Edge case:** if more than 20% of rows have data issues, the tool halts and says so rather than producing a report on bad data — false confidence is worse than no report.

### Step 3 — Review & edit data *(checkpoint before AI touches anything)*
- Anna sees the uploaded data as an editable spreadsheet-style table, not a locked preview.
- She can: edit any cell directly, add a new row, delete a row, add a custom column, or bulk-fix a flagged issue (e.g. fill in a missing job level for 12 people at once).
- The data quality check re-runs live as she edits.
- **Nothing moves to Step 4 until Anna explicitly confirms the data** — deliberate checkpoint, since everything downstream inherits any uncorrected error here.

### Step 4 — AI groups job categories

**What the AI receives:** Job Title, Department, Job Level/Grade, and any recommended/custom field marked "AI should consider this." **Does NOT receive gender or salary** — grouping happens blind to the thing being measured, so groupings can't unconsciously bend toward a convenient answer.

**AI instructions (draft spec):**
> "Group these employees into categories of 'work of equal value,' using only these four factors from the EU's official job evaluation framework: skills required, responsibility level, effort, and working conditions. Do not group by job title alone. For each group, write one plain-language sentence explaining which factors justified the grouping. If a person doesn't clearly fit any group with confidence, place them in an 'ungrouped' set rather than forcing a match."

**Output shown to Anna:**
- Proposed groups with member count and one-line reasoning
- Controls: merge, split, move a person, rename
- Nothing calculates a gap until Anna clicks "Confirm groupings"

**Edge cases:**
- **Too few groups** (AI lumps everyone into 2-3 huge buckets, hiding real gaps) → soft warning to consider splitting
- **One-person groups** → visually distinct from real comparable groups, since no gap can be calculated
- **Conflicting signals** (same title, very different responsibility notes) → surfaced as a flag for Anna, not silently resolved
- **Honest limitation:** "equal value" is a genuinely contested judgment even among human compensation experts — the tool makes AI reasoning visible and keeps a human in the loop, rather than claiming to solve job classification outright.

### Step 5 — Calculate pay gaps

Two separate calculations, not one:

**A. Company-wide numbers:**
- Overall mean/median pay gap
- Overall bonus/variable pay gap
- **Quartile view**: split the *entire company* into 4 equal-sized bands (lowest-paid 25% → highest-paid 25%), showing gender split in each band — reveals structural patterns (e.g. "women are 70% of the lowest-paid quarter")

**B. Per-job-group numbers** (using Step 4's groups):
- Mean/median gap *within* each equal-value group — this is what actually triggers the 5% rule

**Formulas (plain language):**
- Mean gap % = (avg male pay − avg female pay) ÷ avg male pay × 100
- Median gap % = same idea using the middle value instead of the average — resistant to distortion by one high-earning outlier
- All salaries first normalized to full-time-equivalent (annual salary ÷ FTE%)
- Bonus gap = same mean/median formulas applied to bonus/variable pay, plus % of men vs. women who received any bonus

**"Who counts" rule (decided now, not left ambiguous):** include every employee on payroll as of a chosen snapshot date, FTE-adjusted for part-timers; exclude external contractors and agency staff.

**Edge cases:**
- **Single-gender group** → cannot calculate a gap at all; shown as "Cannot calculate — only one gender represented," never as a misleading 0%
- **Mean/median disagree significantly** → flagged with "check for outliers"
- **Zero variable pay in a group** → skip the bonus-gap line rather than showing a meaningless 0%

### Step 6 — AI drafts explanations

**What the AI receives per flagged group:** the group's gap % (mean and median), anonymized employee-level data for that group only (gender, salary, tenure, prior experience, certifications, management responsibility, working conditions), and the country context from Step 1. **Does not** receive the whole company dataset — reasoning stays scoped and auditable.

**AI instructions (draft spec):**
> "For this job group, draft a plain-language explanation for the pay gap using only objective factors present in the data — tenure, job level, certifications, prior experience. Never use gender as a justification. If the data does not support a clear objective explanation, say so explicitly rather than inventing one. Tag your explanation with one of: 'Strong objective explanation,' 'Partial — recommend human review,' or 'No objective explanation found.'"

**Non-negotiable framing:** every explanation is a draft for Anna and legal/HR to review — never presented as a final legal conclusion.

### Step 7 — Compile report & readiness score

**Report structure:**
1. **Cover/summary** — company name (or anonymized placeholder), country, reporting period, snapshot date
2. **Company-wide headline numbers** — overall mean/median gap, bonus gap, quartile view
3. **Job category breakdown** — every group, its gap %, color flag, "reliable" vs. "too small to calculate"
4. **AI-drafted explanations** — each with its confidence tag, and a fixed disclaimer repeated per explanation: *"AI-drafted for HR review. Not a legal determination."*
5. **Needs human review** — consolidated list: ungrouped employees, "no objective explanation" cases, single-gender groups — this becomes Anna's actual to-do list
6. **Compliance Readiness Score** (below)
7. **Methodology appendix** — states the EU 4-factor framework was used for grouping, the gap-math formulas, and the "who counts" inclusion rule

**Compliance Readiness Score — transparent formula, not a mystery number:**
- Data completeness (25%) — % of employees with all required fields filled in
- Categorization completeness (25%) — % of employees successfully grouped vs. "ungrouped"
- Explanation coverage (30%) — % of flagged gaps with a "strong" or "partial" objective explanation
- Documentation completeness (20%) — whether a report has been generated and reviewed

- **Guardrail:** this is an internal *readiness heuristic*, not a legal compliance certification — stated explicitly next to the score. Given fragmented implementation across all 5 target countries, a score implying cross-country legal equivalence would be actively misleading.
- **Design principle:** each component dragging the score down links to the specific action that improves it (e.g. "12 employees missing job level → fix in Step 3") — the score functions as a checklist, not just a grade.

**Audit trail:** every edit — overriding an AI grouping, resolving a data issue, regenerating the report — is timestamped and logged automatically. This turns "we ran an AI tool once" into "we have a documented process," which is the actual evidence a company would need if a pay decision were ever questioned.

---

## 7. User Stories

| # | Priority | As Anna, I want to... | So that... |
|---|---|---|---|
| **Entry & Setup** | | | |
| 1 | Must | try the product with sample data instantly | I can evaluate it before committing my own data |
| 2 | Must | select my country before uploading data | the tool uses the correct currency and terminology automatically |
| **Data Upload & Quality** | | | |
| 3 | Must | upload a CSV of compensation data | I don't have to manually re-enter anything |
| 4 | Must | see an immediate data quality check after upload | I know what needs fixing before wasting time on analysis |
| 5 | Must | edit any cell before the AI processes anything | I stay in control of what the AI sees |
| 6 | Should | add custom columns | I can include data relevant to my company beyond the default template |
| **Job Categorization** | | | |
| 7 | Must | have the AI propose job categories using objective factors | I don't have to manually classify hundreds of roles |
| 8 | Must | see why the AI grouped two roles together | I can trust or correct its reasoning instead of taking it on faith |
| 9 | Must | merge, split, or reassign proposed groups | the categorization reflects my company's real structure |
| 10 | Should | see ambiguous roles flagged as "ungrouped" rather than force-matched | I'm never misled by a confident-looking wrong answer |
| **Gap Detection** | | | |
| 11 | Must | see both mean and median pay gaps | I can tell if one outlier is skewing the picture |
| 12 | Must | see a company-wide quartile view | I can spot structural patterns beyond individual job groups |
| 13 | Must | see groups too small to calculate reliably flagged, not scored | I don't act on statistically meaningless numbers |
| **AI Explanations** | | | |
| 14 | Must | get a plain-language draft explanation for each flagged gap | I'm not starting from a blank page |
| 15 | Must | see a confidence tag on every explanation | I know which ones need real scrutiny before I trust them |
| 16 | Must | have the AI admit when it can't find an objective explanation | I'm never given false reassurance |
| **Reporting & Compliance Readiness** | | | |
| 17 | Must | get one downloadable report combining every finding | I can share it with leadership or a works council directly |
| 18 | Must | see a compliance readiness score with a visible formula | I understand exactly what's driving the number |
| 19 | Should | have each low-scoring factor link to its specific fix | I know exactly what to do next, not just how bad things look |
| 20 | Should | have an audit trail of every edit and override | I have documentation if my process is ever questioned |
| **Portfolio Demo Experience** | | | |
| 21 | Must | (as a recruiter) try the product in one click with sample data | I can evaluate it without preparing a dataset myself |
| 22 | Must | (as a recruiter) clearly see which data is real vs. demo | I trust what I'm looking at |

## 8. Success Metrics

**Track 1 — if this were a real, live product**

| Metric | What it measures | Why it matters |
|---|---|---|
| Reports fully completed (North Star) | Reports where all flags are resolved or explicitly acknowledged | Proxy for actual readiness achieved, not just tool usage |
| Funnel completion rate | % of uploads that reach a finished report | Reveals where people get stuck or give up |
| AI grouping trust | % of AI job groups accepted without edit | Direct measure of grouping accuracy |
| AI explanation usefulness | Spread of confidence tags across explanations | Shows if the AI is genuinely useful or just recognizing its limits |
| Time-to-readiness | Time from upload to compiled report | The core value prop is speed vs. a manual audit — this proves it |

**Track 2 — measuring the portfolio demo itself**

| Metric | What it measures | Why it matters |
|---|---|---|
| Demo completion rate | % of visitors who click "Try Sample Data" and reach the final report | Tests whether the demo itself holds attention end-to-end |
| Time-to-first-value | Seconds from click to first meaningful output | Recruiters won't wait — this has to be fast |
| Interview readiness | Your ability to explain each trade-off's reasoning | Likely a direct interview question in itself |

## 9. Sources Used to Ground This Design
- EIGE "EU-wide guidelines on gender-neutral job evaluation and classification" toolkit (European Commission + European Institute for Gender Equality, published 26 March 2026) — official methodology and templates, source of the 4-factor framework
- UK Government's live Gender Pay Gap Service (gender-pay-gap.service.gov.uk) — closest real, working precedent for report structure, since the EU's own system isn't live yet
- Justly's free public Gender & Ethnicity Pay Gap Calculator (Google Sheets) — real example of raw-data-to-dashboard spreadsheet structure
- Tellent (VP of People, Marieke Drees) — practitioner perspective on cross-country comparability and burden-of-proof shift
- Salary.com 2026 Pay Practices Report — HR confidence-vs-employee-perception gap data

---

## 10. Next Steps
- [x] Formal user stories + success metrics
- [x] Future roadmap documented (Section 12 — Country Compliance Intelligence, V1.5/V2)
- [ ] Data model / technical design (schema for employee records, groups, flags, report)
- [ ] Build working prototype with real AI calls
- [ ] Portfolio case study write-up


---

## 11. Pricing & Go-to-Market Strategy (MVP)

### Pricing Philosophy

PayClarity is positioned as an **AI Compliance Copilot** for HR teams rather than a free reporting utility. The product's value comes from guiding HR through an end-to-end compliance workflow—from importing compensation data to generating audit-ready documentation.

Instead of a permanent free tier, the MVP offers a **14-day free trial** alongside an interactive demo experience. This allows prospective customers to experience the full product before purchasing while maintaining a premium B2B SaaS positioning.

### Free Trial (14 Days)

**Included**
- Full access to the complete seven-step workflow
- Unlimited reports using the built-in sample dataset
- One report using the customer's own uploaded CSV
- AI-powered job categorization
- Pay gap analysis
- AI-generated explanations
- Compliance Readiness Score
- AI Copilot
- Audit Trail
- PDF report generation

**Limitations**
- One organization
- Up to 250 employees
- One real company report
- Exported reports include a subtle "Generated during Free Trial" watermark
- No HRIS integrations
- No team collaboration

### Paid Plans

#### Starter
- Unlimited reports
- Unlimited employee uploads
- AI Copilot
- Compliance reports
- Audit Trail
- Email support

#### Growth
Everything in Starter plus:
- Multiple HR users
- Report version history
- Team collaboration
- Advanced analytics
- Priority support

#### Enterprise
Everything in Growth plus:
- Single Sign-On (SSO)
- API access
- HRIS integrations
- Custom branding
- Dedicated Customer Success Manager
- Enterprise-grade security
- SLA support

### Portfolio Demo Strategy

The landing page should present two primary calls-to-action:

- **Start Free Trial** — for HR teams evaluating PayClarity with their own data.
- **Explore with Demo Data** — instantly launches the complete workflow using the synthetic NordTech GmbH dataset without requiring sign-up or file upload.

This reduces evaluation friction while clearly distinguishing demo data from real organizational data.

### Product Management Rationale

- No permanent free tier because PayClarity delivers business-critical compliance workflows.
- The free trial exposes the complete value proposition without limiting AI capabilities.
- Demo data provides immediate time-to-value for recruiters and evaluators.
- Paid plans scale through collaboration, integrations, and enterprise administration rather than restricting core AI functionality.

---

## 12. Future Roadmap — Country Compliance Intelligence (V1.5 / V2)

**Status: Documented roadmap only. Not built in the current MVP or repo.**

### The signal behind this

Customer discovery surfaced a distinction worth designing around. HR users don't ask *"show me Article 9 of Directive 2023/970."* They ask operational questions:

- *"Do I need annual reporting?"*
- *"Does my company size qualify?"*
- *"What threshold triggers action?"*
- *"Do I need employee representatives involved?"*
- *"What happens if I exceed 5%?"*
- *"What evidence do regulators expect?"*

The job-to-be-done is **decision support**, not **document storage**. A searchable law library answers the wrong question — it hands Anna a PDF when what she needs is a direct answer to "does this apply to me." This reframing is the reason the feature is worth roadmapping at all, even though it isn't being built now.

### Why this stays a roadmap item, not a V1 build

This idea sits close to a boundary this PRD already drew in Section 4: *"Country-by-country legal compliance calculation — implementation is fragmented and shifting across all 27 states; claiming precision here would be dishonest."* A compliance snapshot that states hard thresholds and requirements as fact runs into the same honesty problem if it's not carefully scoped. Three changes make it safe to roadmap without contradicting that earlier scope cut:

1. **Narrowed to the two countries already in the ICP** (Germany, Netherlands) — not a claim of coverage across all 5 target markets or all 27 EU states.
2. **Framed as a snapshot/checklist, not a legal determination** — carries the same "not a legal conclusion" disclaimer already used elsewhere in this PRD for AI-drafted explanations.
3. **Sequenced after the core workflow**, so it doesn't pull build time away from the seven-step loop that actually proves the product.

### V1.5 — Country Compliance Snapshot

- Static, hardcoded reference data for **Germany and Netherlands only** — no live retrieval, no legal database.
- Surfaced as a small card inside **Step 1 (Country & Currency Setup)**, e.g.:

  > **Germany Requirements**
  > ✓ Annual reporting required (250+ employees)
  > ✓ 5% unexplained gap threshold
  > ✓ Works council (Betriebsrat) involvement may be required
  > ✓ Audit trail recommended
  > *This is a readiness reference, not legal advice. Confirm requirements with legal counsel.*

- AI Copilot can reference this snapshot as context when answering questions like *"why was this gap flagged?"* or *"can we submit this report now?"* — the snapshot becomes input the copilot reasons over, not a page Anna has to go read herself.
- Explicitly excluded from V1.5: any country beyond the two in scope, any legal conclusion, any auto-generated action beyond surfacing the snapshot.

### V2 — Regulatory Intelligence Layer

- Full retrieval-augmented system: structured guidance per country retrieved and injected into AI context at the point of relevance, rather than hardcoded.
- Expansion to all 27 member states as implementation stabilizes.
- Change tracking as national transposition laws update.
- Jurisdiction comparison view for multi-country employers.

### Roadmap sequencing (product story)

| Phase | What it is |
|---|---|
| V1 | Compliance workflow platform — the seven-step core loop |
| V1.5 | Country intelligence layer — Germany + Netherlands snapshot, mocked data |
| V2 | Regulatory intelligence platform — full RAG, all member states, live updates |

This progression — workflow first, then narrow contextual intelligence, then a full retrieval system — is itself the product argument: features earn their place once the core workflow is proven, not before.
