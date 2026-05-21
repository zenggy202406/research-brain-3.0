---
name: grant-writer
description: "Interactive grant proposal writer with Research Knowledge Base integration. Walks the user through proposal sections (Project Summary, Specific Aims, Background & Significance, Research Design, Expected Outcomes, Timeline, Budget Justification) with KB-informed suggestions. Agency-aware for MOST/NSTC (Taiwan), NSF, NIH, EU Horizon. Uses Layer 3 claims/arguments for evidence base, Layer 2 field intelligence for gap framing, and Layer 1 researcher profile for track record. Enforces grounding policy and evidence integrity rules. Triggers on: write grant, grant proposal, funding application, research proposal, MOST proposal, NSF proposal, specific aims, 寫計畫, 研究計畫, 科技部計畫, 國科會計畫."
metadata:
  version: "1.0.0"
  created: "2026-05-20"
  updated: "2026-05-20"
  depends_on: "docx"
  status: active
---

# Grant Writer

An interactive, mentored skill for writing research grant proposals. Takes the user from their research idea through structured proposal drafting — with agency-specific formatting, KB-grounded evidence, and the user involved at every decision point.

---

## Trigger Conditions

### Trigger Keywords

**English:** write grant, grant proposal, funding application, write proposal, research proposal, MOST proposal, NSF proposal, NIH proposal, EU Horizon proposal, project proposal, specific aims page, write my grant, help me write a proposal, funding proposal, grant application

**中文:** 寫計畫, 研究計畫, 科技部計畫, 國科會計畫, NSTC計畫, 撰寫計畫書, 補助申請, 研究補助, 計畫書撰寫

### Auto-Activation Conditions

This skill should activate when:
1. **User asks to write a grant proposal** or funding application
2. **User mentions a specific funding agency** (MOST, NSTC, NSF, NIH, EU Horizon)
3. **User wants to write specific aims** or a project summary
4. **User has a KB project** and wants to convert their research into a proposal

### Does NOT Trigger

| Scenario | Use Instead |
|----------|-------------|
| User wants a full research paper | paper-writer |
| User wants only one paper section (Methods, Discussion, etc.) | The specific section writer |
| User wants a literature review | lit-review-generator |
| User wants to review an existing proposal | peer-reviewer (grant-review mode) |
| User wants to research a topic (not write yet) | article-search + paper pipeline |

---

## Knowledge Base Integration

### Evidence Integrity Rules (Shared)

**Before writing any prose, read and apply:** `shared/evidence-integrity-rules.md`

Grant proposals require particular attention to Rule 2 (evidence-first — every significance claim must trace to evidence) and Rule 7 (confidence calibration — do not overstate preliminary findings).

### Writing Quality Check (Shared)

**Apply during self-review:** `shared/writing-quality-check.md`

Grant proposals should be clear and persuasive but not hyperbolic. Pay extra attention to Section A (flagged terms) — terms like "groundbreaking," "cutting-edge," and "paradigm" are especially tempting in grant rhetoric and especially flagged.

### Style Calibration (Shared)

If `layer1-researcher/writing-calibration/style-profile.yaml` exists, apply cautiously. Grant prose is typically more direct and persuasive than journal prose — formality may shift slightly compared to papers.

### Grounding Policy

During writing, strictly observe this priority:
1. **Layer 3 is primary** — significance claims, research questions, and methodology draw from `overview.md`, `claims.yaml`, and `arguments.yaml`
2. **Layer 2 is supportive** — field intelligence (gaps, open questions, theoretical constraints) becomes the "why this matters" framing; method nodes inform design rationale
3. **Layer 1 informs track record** — `my-publications/` provides preliminary data citations; researcher profile provides methodological strengths
4. **External knowledge is minimal** — do NOT introduce claims or statistics not in the KB
5. **Unsupported significance claims require user confirmation** — "⚠️ UNSUPPORTED: [claim]. I can't find evidence for this in the KB. Can you provide a source?"

### Data Sources in KB Context

Load from the active project folder:

1. **Project overview** (`overview.md`) — Research questions, aims, significance, expected contributions. Primary source for the proposal narrative.

2. **Claims** (`claims.yaml`) — Evidence base for Background & Significance, preliminary data support.

3. **Arguments** (`arguments.yaml`) — Structured reasoning units connecting evidence to conclusions. These anchor the significance narrative.

4. **Papers reference** (`papers-reference.md`) — Source papers for citations throughout the proposal.

5. **Competing explanations** (`competing-explanations.md`) — Alternative approaches the proposal should position against.

6. **Layer 2 field intelligence**:
   - GAP entries → "why this research is needed" framing
   - Open questions → alignment with field priorities
   - Theoretical constraints → what the proposed work respects or challenges
   - Research guides → methodological precedents

7. **Layer 1 researcher profile**:
   - `my-publications/` → preliminary data, prior work citations, track record evidence
   - `rules/methodological-preferences.md` → design rationale
   - Researcher model → expertise areas for team qualification statements

---

## Agency Templates

Grant-writer uses agency-specific section structures. Templates are stored in `references/agency-templates/` (to be populated as needed).

### Supported Agencies

| Agency | Region | Key Sections |
|--------|--------|-------------|
| **MOST/NSTC** | Taiwan | 摘要, 研究動機與目的, 文獻探討, 研究方法, 預期成果, 經費需求 |
| **NSF** | USA | Project Summary, Project Description (intro, background, proposed work, broader impacts), References, Budget Justification, Data Management Plan |
| **NIH** | USA | Specific Aims, Significance, Innovation, Approach, Timeline, Budget |
| **EU Horizon** | EU | Excellence, Impact, Implementation, Budget |
| **Generic** | Any | Project Summary, Background, Objectives, Methods, Expected Outcomes, Timeline, Budget |

If the user's agency is not listed, use the Generic template and adapt.

---

## Overview: The Full Workflow

```
Phase 1: SCOPE           → Identify agency, read KB, confirm proposal parameters
Phase 2: SPECIFIC AIMS   → Draft the aims/objectives page (the proposal's backbone)
Phase 3: SIGNIFICANCE    → Draft Background & Significance (draws from lit-review data)
Phase 4: INNOVATION      → Articulate what's new (if agency requires it)
Phase 5: APPROACH        → Draft Research Design & Methods (draws from method-writer data)
Phase 6: OUTCOMES        → Expected outcomes, timeline, broader impact
Phase 7: BUDGET          → Budget justification (user provides numbers, skill provides prose)
Phase 8: ABSTRACT        → Generate Project Summary/Abstract from completed sections
Phase 9: INTEGRITY CHECK → Run integrity-verification.md on all citations
Phase 10: REVIEW         → Optionally delegate to peer-reviewer (grant-review mode)
Phase 11: COMPILE        → Assemble and format final document
```

Each phase involves the user. No phase proceeds without user confirmation.

---

## Phase 1 — Scope the Proposal

### 1a. Identify Agency and Program

Ask the user:
> "Which funding agency and program are you applying to? (e.g., MOST/NSTC Individual Research Grant, NSF CAREER, NIH R01)"

If they're unsure, use the Generic template.

### 1b. Read KB State

In KB context, read:
- `overview.md` — existing research questions and aims
- `claims.yaml` — available evidence
- `arguments.yaml` — existing reasoning structures
- Layer 2 field intelligence — gap statements and open questions
- Layer 1 `my-publications/` — preliminary data

### 1c. Confirm Proposal Parameters

> **Here's what I've gathered from your KB project:**
>
> - **Research area:** [from overview.md]
> - **Key questions:** [RQs]
> - **Evidence base:** [N] claims from [N] papers
> - **Preliminary data:** [what's available from my-publications]
> - **Known gaps your work addresses:** [from Layer 2]
>
> **Please also tell me:**
> - Target project duration (years)
> - Approximate budget range
> - Team members (if multi-PI)
> - Any specific program requirements or page limits

Wait for confirmation.

---

## Phase 2 — Specific Aims / Objectives

This is the most critical page. It must convey: what, why, how, and so what.

### 2a. Draft Structure

For NIH-style Specific Aims:
1. Opening paragraph: the problem and its importance (1-2 sentences of broad context → the specific gap → your long-term goal → the objective of this proposal)
2. Central hypothesis and rationale (1 paragraph)
3. Specific Aims (numbered, each with a brief rationale and approach)
4. Closing: expected outcomes and impact (1 paragraph)

For MOST/NSTC-style:
1. 研究動機 (Research motivation — what gap exists)
2. 研究目的 (Research objectives — what you will do)
3. 預期貢獻 (Expected contributions — why it matters)

### 2b. Write and Iterate

Draft the aims page, present to user, iterate until they're satisfied. This page sets the direction for everything else — get it right before proceeding.

---

## Phase 3 — Background & Significance

### 3a. Evidence Gathering

Draw from:
- `claims.yaml` and `arguments.yaml` for the evidence narrative
- Layer 2 GAP entries for "why this matters" framing
- `papers-reference.md` for citations

Structure: move from broad context → specific problem → what's been tried → what's missing → why your approach is promising.

### 3b. Draft Paragraph by Paragraph

Follow the same interactive pattern as other writing skills: outline first, then one paragraph at a time with user confirmation.

### 3c. Significance Framing

Every significance claim must trace to evidence. The narrative should build an argument structure:
1. The problem is important (cite prevalence, impact, or cost data)
2. Current approaches are insufficient (cite limitations from KB claims)
3. A specific gap exists (cite Layer 2 GAP entries)
4. This proposal addresses that gap (connect to Specific Aims)

---

## Phase 4 — Innovation (if required)

Some agencies (NIH, EU Horizon) require an explicit Innovation section. Draft:
- What is conceptually novel (new theoretical framing, new construct)
- What is methodologically novel (new design, new measurement, new population)
- What is technically novel (new tool, new analysis approach)

Ground each innovation claim in the KB — show that the field hasn't done this before by citing the absence in Layer 2 or the gap statements.

---

## Phase 5 — Research Design & Methods (Approach)

### 5a. Draw from KB

Use the same sources as method-writer:
- `overview.md` → research design
- Layer 2 methods → paradigm context
- Layer 1 `rules/methodological-preferences.md` → design choices

### 5b. Grant-Specific Adaptations

Grant methods differ from paper methods:
- **Future tense**: describe what you WILL do, not what you DID
- **Justify every choice**: why this design? why this sample size? why this instrument?
- **Address feasibility**: timeline, preliminary data showing the approach works
- **Risk mitigation**: potential problems and how you'll address them
- **Power analysis**: sample size justification with expected effect sizes (from preliminary data or literature)

### 5c. Timeline

Generate a timeline table or Gantt chart description:
- Year-by-year or phase-by-phase breakdown
- Milestones and deliverables
- Align with specific aims

---

## Phase 6 — Expected Outcomes and Broader Impact

### 6a. Expected Outcomes

For each Specific Aim:
- What data/findings will be produced
- How they contribute to the field
- Publication/dissemination plan

### 6b. Broader Impact

Agency-specific:
- **NSF**: Education, training, broadening participation, societal benefit
- **NIH**: Clinical relevance, health impact, training plan
- **MOST/NSTC**: Academic contribution, practical application, policy relevance
- **EU Horizon**: Societal challenges, sustainability, open science

Ground broader impact claims in the researcher's actual track record (Layer 1) and the field context (Layer 2).

---

## Phase 7 — Budget Justification

The user provides the budget numbers. Grant-writer provides the prose justification:

- **Personnel**: why each person is needed, what they'll do, % effort
- **Equipment**: why this specific equipment, why it can't be shared
- **Travel**: purpose of each trip (conferences, data collection, collaboration)
- **Supplies**: what consumables, why these quantities
- **Other**: participant compensation, publication costs, etc.

Never fabricate budget numbers. If not provided, ask.

---

## Phase 8 — Project Summary / Abstract

Generate from completed sections, following agency word limits:
- Typically 250-500 words
- Must stand alone as a summary of the entire proposal
- Include: problem, objectives, methods, expected outcomes, significance

---

## Phase 9 — Integrity Check

Run `shared/integrity-verification.md` focusing on:
- All cited literature exists and is accurate
- Preliminary data claims are traceable
- No fabricated statistics or effect sizes
- Significance claims are supported

---

## Phase 10 — Review (Optional)

If the user wants feedback before submission, delegate to **peer-reviewer** in **grant-review mode**:
- Evaluates significance, innovation, feasibility
- Assesses methodology rigor, timeline realism, budget-method alignment
- Checks for fatal flaws, scope creep, unfunded mandates

---

## Phase 11 — Compile and Deliver

Assemble all sections into a formatted document following agency guidelines.

> **Your grant proposal is ready.** [title], targeting [agency/program].
>
> [View your proposal](link)

---

## Common Failure Modes to Avoid

- **Significance inflation**: "This will revolutionize the field" without evidence. Every significance claim needs a citation.
- **Vague methodology**: "We will use advanced statistical methods" — name the specific methods and justify them.
- **Missing feasibility evidence**: If claiming you can do X, show you've done something similar (preliminary data from my-publications).
- **Budget-method misalignment**: If the methods require equipment, it must be in the budget. If the budget includes travel, the methods must explain why.
- **Generic broader impact**: "This will benefit society" — be specific about how and for whom.
- **Scope creep**: Three specific aims are typical. Five is too many for most grants. Each aim should be achievable within the timeline.
- **Ignoring page limits**: Agency page limits are strict. Track word count against limits throughout drafting.
