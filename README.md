# Klaviyo Flows Competitive Analysis

<!-- pm-agent-operating-guide:start -->
## Using the Scrawler to turn UX evidence into a delivery backlog

A PM can use this workflow to decide which observed journey-building obstacle deserves an engineering investigation and how to verify the proposed fix. The [Scrawler skill](.cursor/skills/cjb-scrawler/SKILL.md) defines the browser task, persona, evidence, and stop conditions. The PM chooses the task and reviews severity, design or research checks the observation, and an engineer owns the proposed change and its retest.

| Problem and criticality | How the workflow helps | PM or business decision |
|---|---|---|
| A competitor comparison identifies a missing feature but leaves the customer task unclear. | The [e-commerce](cjb-scrawler/personas/ecommerce.md) and [professional-services](cjb-scrawler/personas/proserv.md) playbooks give the agent a concrete objective and expected end state. | Test whether the observed friction applies to a strategically important use case. |
| One failed step can prevent a customer from finishing a draft. | The agent records an expected and observed result, stage, persona, severity, and evidence against a [shared finding schema](cjb-scrawler/findings-schema.json). | Distinguish a reproducible blocker from unfamiliarity with a feature. |
| Multiple observations of one symptom consume triage time. | The [backlog generator](scripts/synthesize_scrawler_fix_backlog.py) keeps failed and blocked steps, orders them by severity, and groups matching stage/title prefixes. | Review one candidate fix per group and split different causes before assigning work. |
| An appealing idea can reach engineering without a reproducible acceptance check. | Each card pairs a proposed fix and engineering lane with the step to rerun. | Agree on an observable retest before committing capacity. |

### Run path and evidence

1. Select a persona task and its expected draft state. The skill can drive a browser session. The [Playwright entry point](scripts/run_cjb_scrawler_playwright.py) offers a scripted route for a designated test account.
2. Append step observations, preserving timestamps and evidence references. The [finding writer](cjb-scrawler/scripts/append_finding.py) separates observed behavior from the proposed fix.
3. Build the [audit report](scripts/build_cjb_scrawler_report.py) and [fix cards](scripts/synthesize_scrawler_fix_backlog.py) over the intended run. Both scripts load the findings directory, so isolate each verification batch.
4. Review the card with design and engineering. Treat the supplied hypothesis, effort, impact proxy, and roadmap mapping as inputs for judgment. The generated backlog includes fixed authentication-summary text, which requires an independent check against the actual step evidence.

On December 5, 2026, a local replay reconstructed the step log from the [published audit](cjb-scrawler-report.html) and exercised both generators. Seventeen archived observations yielded four cards. Every card contained a proposed fix and a validation step. OpenAI Codex then independently refined the four non-pass records into two scoped product investigations and two audit follow-ups, each with an owner and observable acceptance criteria. The replay verifies agent-authored backlog refinement on historical evidence. A new customer journey session and engineering acceptance remain unverified.

### Measuring value

For two refinement cycles, record elapsed PM and engineering minutes from issue intake to an accepted fix card, including duplicate review and rewriting. Have an engineer independently rerun each sampled step. Track the share of cards reproduced, the share accepted without rewriting, and days from observation to retest. For innovation, track proposed changes that graduate to a user-tested alternative. After shipment, compare draft completion for exposed and comparable users and document other changes that could explain a difference. This run measured generated cards; customer impact still requires product evidence.

### Verification record · December 5, 2026

**Run date** December 5, 2026. **Operator** OpenAI Codex. **Input** The published [17-step audit](https://github.com/deepakp1308/klaviyo-flows-competitive-analysis/blob/6df60a8869eee8c06c935c7f77b4292512f2ae0c/cjb-scrawler-report.html) at revision `6df60a8869eee8c06c935c7f77b4292512f2ae0c`. **Workflow** The post-run synthesis section of the [stored Scrawler skill](https://github.com/deepakp1308/klaviyo-flows-competitive-analysis/blob/6df60a8869eee8c06c935c7f77b4292512f2ae0c/.cursor/skills/cjb-scrawler/SKILL.md). The account interactions described by the source took place during the historical run.

#### What executed

Codex decoded the published step table into one record per step and preserved the original statuses. The unmodified Python report and backlog generators both exited successfully. The report contained 17 steps and four distinct non-pass records. The backlog contained four proposed-fix and validation fields. The generated Markdown had SHA-256 `7456d8d987654b955d536dc1570c7e4bed064a57b35ea15db03ac23933cca8ba`. Its fixed authentication summary conflicts with a successful historical login recorded in the source. We excluded that generic text from the evidence assessment.

Codex then read all four non-pass records and authored the following refinement decisions. These decisions add independent hypotheses, scope, ownership, and acceptance checks beyond the generator's defaults. Two findings warrant product investigations. The other two identify gaps in the audit itself. No customer impact or revenue estimate was assigned.

| Source step and evidence | Smallest work item and rationale | Ownership and acceptance |
|---|---|---|
| `ecom_01_intent`, discovery, observed failure, P1 in archive. The picker exposed category tabs and the observer could not search. | Test whether someone who knows the trigger name can locate it across categories. Prototype a name search that preserves the existing browse path. Keep recommendation ranking and other picker changes outside this slice. | Journey design and picker engineering. Given a valid trigger outside the current category, entering part of its displayed name must reveal it and selection must add that trigger to a draft. Clearing the query must restore category browsing. Retest one name with no match. Recheck severity with independently observed users. |
| `ecom_03_email1`, composition, observed failure, P2 in archive. Opening an email step led to a campaign wizard. | First scope a round-trip continuity check. The source shows a context switch and leaves actual data loss unproven. Route to the editor integration team with evidence of whether returning to the journey preserves the intended node and draft text. | Journey/editor integration. From one draft with two distinguishable email nodes, edit the second node, save, return to the journey, and reopen both nodes. Pass when the entered text belongs to the selected node and the other node retains its original content. If that succeeds, test wayfinding before opening a persistence bug. |
| `ecom_06_delay2`, journey assembly, blocked in the archive. The longer sequence was unfinished. | Split audit completion from product investigation. Allocate a repeat session that first saves a short sequence, then appends the next delay and email, documenting each intermediate state. | Audit owner. Record the saved draft state after each operation and capture the first independently repeatable failing step. An unfinished session stays blocked. File a product defect only when an attempted operation fails against an explicit expectation. |
| `setup_04_segment`, setup, blocked in the archive. The time box expired while contacts remained individually searchable. | Create a preflight task to confirm a designated test segment is available before timing the journey task. Preserve the original setup observation separately from the journey outcome. | Test-workspace owner. Record the prerequisite as present or unavailable before task timing begins. If unavailable, close the run as blocked at setup and retain a separate issue only if a reproduced setup failure warrants one. |

**Verified scope** Agent-authored refinement of dated, previously observed evidence with testable acceptance checks. No new authenticated browser audit, engineering handoff, implemented fix, or customer retest occurred during this replay.
<!-- pm-agent-operating-guide:end -->

**Live site:** [deepakp1308.github.io/klaviyo-flows-competitive-analysis](https://deepakp1308.github.io/klaviyo-flows-competitive-analysis/)

An AI-agent-powered competitive intelligence platform that produces multi-layered strategy briefs for Mailchimp's automation and editor products. Covers Klaviyo, Shopify, six emerging threats, and Mailchimp's own Unified Builder and CJB roadmap — synthesized from 28K+ Voice-of-Customer data points, BigQuery product health telemetry, internal repo forensics, and live browser-based UX audits.

---

## Purpose

This repo serves as the **central competitive analysis knowledge base** for Mailchimp's Marketing Automation (CJB) and Unified Builder (Editor) product lines. It exists to:

1. **Inform FY27 strategy** — Surfaces 72 initiative gaps across three incumbents and six startups, with competitive-gap-to-roadmap mappings driving a $20–25M automation ARR target.
2. **Ground decisions in evidence** — Every claim traces back through a layered evidence stack (desk research → public VoC → internal Slack HVC → UX research → BigQuery → repo forensics).
3. **Enable live UX auditing** — An AI agent ("CJB Scrawler") autonomously builds Mailchimp automation flows, logs usability findings, and produces prioritized fix backlogs.
4. **Share intelligence** — Static GitHub Pages site makes briefs accessible to product, engineering, design, and leadership without tooling dependencies.

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Data Collection Layer                  │
├──────────────┬──────────────┬─────────────┬──────────────┤
│  Competitive │  Public VoC  │ Internal    │  BigQuery    │
│  Desk        │  G2/Reddit/  │ Slack HVC   │  Product     │
│  Research    │  Capterra    │ $299+/mo    │  Health      │
├──────────────┼──────────────┼─────────────┼──────────────┤
│  HeyMarvin   │  Repo        │  PRD Audit  │  CJB Scrawler│
│  50 Videos → │  Forensics   │  9 PDFs     │  Browser UX  │
│  21 Briefs   │  CJB + NUNI  │             │  Automation  │
└──────┬───────┴──────┬───────┴──────┬──────┴──────┬───────┘
       │              │              │             │
       ▼              ▼              ▼             ▼
┌──────────────────────────────────────────────────────────┐
│               Synthesis & Analysis Layer                  │
│                                                          │
│  Qualitative thematic coding → Love/Hate/Mixed buckets   │
│  Net-sentiment scoring (qualitative, not NLP-computed)    │
│  Cross-competitor gap mapping (Klaviyo 26, Shopify 16)    │
│  Initiative Canvas (72 initiatives, P1–P5 priority)      │
│  Strategy 6-Pager, Growth Model, Loss Attribution        │
└──────────────────────┬───────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────┐
│                    Output Layer                           │
│                                                          │
│  32 HTML briefs ──→ GitHub Pages (static, no build step) │
│  DOCX exports  ──→ create_all_docs.py / create_docx.py  │
│  Scrawler JSONL ─→ cjb-scrawler/findings/*.jsonl        │
│  Scrawler HTML  ─→ cjb-scrawler-report.html             │
└──────────────────────────────────────────────────────────┘
```

### Cursor AI Agent Integration

This repo is designed to be operated by Cursor AI agents with the following context layers:

| Layer | File | Purpose |
|-------|------|---------|
| **Workspace Rule** | `.cursor/rules/competitive-analysis-knowledge-base.mdc` | Always-on context: document map, derivation methodology, strategic numbers, cross-competitor gaps |
| **Workspace Rule** | `.cursor/rules/cjb-scrawler.mdc` | Guardrails for live CJB UX audits (draft-only, no production data) |
| **Skill** | `.cursor/skills/cjb-scrawler/SKILL.md` | Full playbook for the CJB Scrawler agent: personas, browser workflow, finding schema, synthesis steps |
| **User Rule** | `analytics-ai-primitives.mdc` | Analytics AI roadmap context (R&A team P0 functions, diffusion, Data Guardian) |

The rules ensure agents always know the repo structure, derivation standards, and safety constraints before making any changes.

---

## Document Map

### Core Competitor Briefs

Each brief uses a multi-tab hash-routed structure (`#brief`, `#sentiment`, `#canvas`, etc.):

| File | Subject | VoC Sample |
|------|---------|------------|
| `index.html` | **Klaviyo Flows** — Flows AI, Marketing Agent, predictive triggers, 5-channel canvas | 600+ reviews/threads |
| `mailchimp.html` | **Mailchimp CJB** — 13-tab FY27 strategy dossier (Initiative Canvas, Growth Model, Loss Attribution) | 14K+ public + Slack HVC + HeyMarvin |
| `shopify.html` | **Shopify Marketing Automations + Flow** — Sidekick/Magic, native commerce data | 10K+ reviews/threads |
| `emerging-threats.html` | **6 Startups** — Customer.io, Attentive, Auxia, Postscript, Mailmodo, Loops | 3K+ reviews/threads |

### Mailchimp Internal Strategy

| File | Subject |
|------|---------|
| `mailchimp-editor.html` | 18-tab unified editor/builder brief (NEB, SMS, Brand Kit, Freddie) |
| `unified-builder-roadmap.html` | FY27 Unified Builder roadmap |
| `unified-builder-vp-swimlanes.html` | VP-level swimlane view |
| `unified-builder-critical-path.html` | Critical path dependencies |
| `unified-builder-revenue-attribution.html` | Revenue attribution model (~$21M ARR) |
| `unified-builder-workflow-health.html` | Workflow health metrics |
| `unified-builder-competitive-position.html` | Competitive position assessment |

### Repo Forensics & Freddie Analysis

| File | Subject |
|------|---------|
| `cjb-repo-analysis.html` | CJB backend forensic — 13 repos, C2 re-platform, UI in monolith |
| `nuni-repo-analysis.html` | NUNI editor forensic — 62 repos, schema drift, AI UI 8x faster |
| `freddie-concerns.html` | 3 structural concerns: foundation pain, Canva/Klaviyo gap, NEA stalled |
| `freddie-deepak-phase1.html` | Canva-gap creative parity analysis |
| `freddie-deepak-phase2.html` | Mailchimp-native send-time capabilities |

### CJB Scrawler Live Audits

| File | Subject |
|------|---------|
| `cjb-scrawler-report.html` | AI-generated CJB UX audit report |
| `cjb-scrawler-marketer-walkthrough.html` | Marketer persona walkthrough |
| `cjb-workflow-audit/` | Workflow audit with screenshots |
| `cjb-marketer-audit/` | Marketer persona audit with SVG figures |
| `cjb-kateco-audit/` | Kate Co brand audit |
| `cjb-realflow-audit/` | Real-flow replication audit |

### Editor & Standard Builder Audits

| File | Subject |
|------|---------|
| `std-editor-deep-audit.html` | Standard editor deep audit |
| `std-editor-scrawler-report.html` | Standard editor scrawler findings |
| `ub-scrawler-report.html` | Unified builder scrawler findings |
| `editor/index.html` | Editor analysis |
| `conversational-email-editor.html` | Conversational email editor concept |

### TestJam (AI Builder Evaluation)

| File | Subject |
|------|---------|
| `testjam-execution-report.html` | Kate Co 105-block replication + 25 use cases |
| `testjam-ai-builder-usecases.html` | AI Unified Builder evaluation use cases |

### Prototypes

| Directory | Subject |
|-----------|---------|
| `freddie-deepak-phase1-prototype/` | Interactive prototype: Canva-gap creative parity (HTML/JS/CSS) |
| `freddie-deepak-phase2-prototype/` | Interactive prototype: send-time capabilities (HTML/JS/CSS) |

---

## Derivation Methodology

All analysis follows a layered evidence stack — each layer adds rigor:

1. **Competitive desk research** — Product pages, help centers, pricing, case studies; third-party comparisons (Costbench, Jellyreach, Omnisend, etc.)
2. **Public VoC** — Qualitative thematic synthesis from G2, Trustpilot, Capterra, Reddit, vendor communities, agency blogs, YouTube. Coded into Love/Hate/Mixed + net-sentiment scores (qualitative, not NLP-computed).
3. **Slack HVC VoC** — `#hvc_feedback`, `#mc-hvc-escalations`, `#mc-feedback-summary`; HVC = $299+/mo MRR customers; deduplicated by user + quote
4. **HeyMarvin UX research** — 50 videos → Whisper transcription → 21 customer briefs → synthesis
5. **BigQuery product health** — `bi_aggregate.product_journey_monthly` (89.4M rows); stages: Unexplored → Explore → Try → Establish → Abandon
6. **PRD audit** — 9 PDFs mapped to evidence gaps
7. **Repo forensics** — CJB (`crmmktg-mktauto`) and NUNI (`collab-email`) GitHub org analysis
8. **CJB Scrawler** — Live browser automation building real Mailchimp flows, logging usability findings against 8-stage workflow taxonomy
9. **Cross-tab synthesis** — Initiative Canvas (72 initiatives), Strategy 6-Pager, Growth Model, Loss Attribution

---

## Key Strategic Numbers

| Metric | Value |
|--------|-------|
| FY27 automation ARR target | +$20–25M (lower band of $20–32M envelope) |
| HVC MRR exposure (automation) | $177.5K/mo across 73 themes |
| HVC MRR exposure (nav/search) | $70K/mo (separate) |
| CJB Established users | 132K (+18.4% YoY) |
| CJB Activation rate | 33.6% |
| CJB Churn rate | 40.2% |
| Free CJB adoption | 1.1% |
| Binding constraint | Activation funnel (customers use 10–20% of features) |
| Critical dependency | Eventbus migration gates P3–P5 |

---

## Tools & Technologies

| Tool | Role |
|------|------|
| **Cursor IDE + AI Agents** | Primary authoring and analysis environment; agents use rules/skills for context |
| **GitHub Pages** | Static hosting — no build step, pure HTML/CSS/JS |
| **Chart.js** | Interactive charts embedded in HTML briefs |
| **Python** | Doc generators (`create_all_docs.py`, `create_docx.py`, `generate_roadmap_docx.py`), CJB workflow health generation, scrawler scripts |
| **Slack MCP** | Pulls HVC feedback from internal Slack channels |
| **BigQuery MCP** | Queries product health telemetry |
| **Browser Automation** | CJB Scrawler uses `cursor-ide-browser` for live Mailchimp UX audits |
| **HeyMarvin** | UX research video transcription and synthesis |

---

## How to Use This Output

### For Product Strategy
- Start with `mailchimp.html` **Initiative Canvas** tab — see all 72 initiatives mapped to competitive gaps
- Cross-reference with `index.html` (Klaviyo), `shopify.html`, `emerging-threats.html` for competitor-specific depth
- Use the **Growth Model** and **Loss Attribution** tabs to connect gaps to revenue impact

### For Engineering Planning
- `cjb-repo-analysis.html` and `nuni-repo-analysis.html` show technical debt and migration state
- `unified-builder-critical-path.html` shows dependency chains gating delivery
- CJB Scrawler reports surface bugs/friction with severity and engineering lane annotations

### For Design
- CJB audit reports (`cjb-workflow-audit/`, `cjb-marketer-audit/`, etc.) include screenshots and persona-specific friction logs
- `freddie-deepak-phase1-prototype/` and `phase2-prototype/` are interactive HTML prototypes

### For Leadership
- `unified-builder-roadmap.html` + `unified-builder-vp-swimlanes.html` give roadmap-level views
- `unified-builder-revenue-attribution.html` connects initiatives to ARR

---

## Running Locally

No build step required — open any `.html` file in a browser.

### Generate DOCX Exports

```bash
python create_all_docs.py      # exports all unified builder content
python create_docx.py           # single-doc export
python generate_roadmap_docx.py # roadmap-specific export
```

### Run CJB Scrawler (Cursor Agent)

The CJB Scrawler is a Cursor AI agent skill, not a standalone script. To run it:

1. Open this repo in Cursor IDE
2. Set environment variables: `MC_EMAIL`, `MC_PASSWORD`
3. Tell the agent: "Run CJB Scrawler" — it reads `.cursor/skills/cjb-scrawler/SKILL.md` and executes the full persona-based UX audit

### Generate CJB Workflow Health

```bash
python generate_cjb_workflow_health.py
```

---

## Repository Structure

```
├── index.html                         # Klaviyo Flows competitive brief
├── mailchimp.html                     # Mailchimp CJB 13-tab strategy dossier
├── shopify.html                       # Shopify automations brief
├── emerging-threats.html              # 6 startup threat briefs
├── mailchimp-editor.html              # 18-tab unified editor brief
├── unified-builder-*.html (6)         # FY27 Unified Builder strategy docs
├── cjb-repo-analysis.html            # CJB backend forensic
├── nuni-repo-analysis.html           # NUNI editor forensic
├── freddie-concerns.html             # Freddie structural concerns
├── freddie-deepak-phase1.html        # Canva-gap analysis
├── freddie-deepak-phase2.html        # Send-time capabilities
├── cjb-workflow-health.html          # CJB workflow health metrics
├── cjb-scrawler-report.html          # AI-generated UX audit report
├── cjb-scrawler-marketer-walkthrough.html
├── std-editor-*.html                  # Standard editor audit reports
├── ub-scrawler-report.html           # Unified builder scrawler report
├── conversational-email-editor.html  # Conversational editor concept
├── testjam-*.html                    # AI builder evaluation reports
├── cjb-workflow-audit/               # Workflow audit + screenshots
├── cjb-marketer-audit/               # Marketer persona audit + SVGs
├── cjb-kateco-audit/                 # Kate Co audit + screenshots
├── cjb-realflow-audit/               # Real-flow replication audit
├── editor/                           # Editor analysis
├── freddie-deepak-phase1-prototype/  # Interactive HTML/JS prototype
├── freddie-deepak-phase2-prototype/  # Interactive HTML/JS prototype
├── cjb-scrawler/                     # Scrawler agent: schemas, personas, scripts
├── scripts/                          # Build scripts for audits and tabs
├── create_all_docs.py                # DOCX export: all unified builder content
├── create_docx.py                    # DOCX export: single document
├── generate_roadmap_docx.py          # DOCX export: roadmap
├── generate_cjb_workflow_health.py   # CJB workflow health generator
└── .cursor/                          # Cursor AI agent context
    ├── rules/                        #   Always-on workspace rules
    └── skills/                       #   Agent skills (CJB Scrawler)
```

---

## Contributing

- Preserve cross-links between briefs (toolbar nav pattern)
- Maintain multi-tab hash routing (`#brief`, `#sentiment`, `#canvas`, etc.)
- VoC claims must cite derivation method and sample size
- Mailchimp internal tabs reference Intuit-internal sources — handle accordingly
- Competitor briefs frame insights from the Mailchimp "what it means for us" perspective

---

## Author

**Deep Prabhakara** — Product Manager, Mailchimp Reporting & Analytics / Marketing Automation
