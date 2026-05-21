---
name: method-writer
description: "Interactive Methods section writer for research papers with Research Knowledge Base integration. Reads the project's research design from overview.md, confirms methodology details with the user, generates a paragraph-level outline organized by standard subsections (Participants, Measures, Procedures, Data Analysis), then writes one paragraph at a time with user confirmation. Uses Layer 3 claims for measurement descriptions, Layer 2 methods for paradigm context, and Layer 1 methodological preferences for design framing. Enforces grounding policy and evidence integrity rules. Triggers on: write methods, methods section, draft methodology, describe my research design, write participants, write procedures, write measures, 寫方法, 方法章節, 研究設計."
metadata:
  version: "1.0.0"
  created: "2026-05-20"
  updated: "2026-05-20"
  depends_on: "docx"
  status: active
---

# Method Writer

An interactive, mentored skill for writing the Methods section of a research paper. Takes the user from their research design through structured subsection drafting — Participants, Measures, Procedures, and Data Analysis — with the user involved at every decision point.

---

## Trigger Conditions

### Trigger Keywords

**English:** write methods, write the methods, methods section, draft methodology, methodology section, describe my research design, write participants section, write procedures, write measures, data analysis section, research design section, write my methods, help me write the methods

**中文:** 寫方法, 撰寫方法, 方法章節, 研究設計, 研究方法, 參與者描述, 程序描述, 測量工具, 資料分析

### Auto-Activation Conditions

This skill should activate when:
1. **User asks to write the Methods section** specifically (not a full paper)
2. **User wants to describe their research design** for a manuscript
3. **User needs to write up participants, measures, procedures, or analysis**
4. **paper-writer delegates** the Methods writing stage

### Does NOT Trigger

| Scenario | Use Instead |
|----------|-------------|
| User wants a full research paper (all sections) | paper-writer |
| User wants a literature review | lit-review-generator |
| User wants to write the Introduction section | intro-writer |
| User wants to write the Discussion section | discussion-writer |
| User wants a grant proposal methodology | grant-writer |
| User wants to evaluate methodology quality | peer-reviewer |

---

## Knowledge Base Integration

### Evidence Integrity Rules (Shared)

**Before writing any prose, read and apply:** `shared/evidence-integrity-rules.md`

All 7 rules are mandatory during every writing phase. Methods sections require particular attention to Rule 1 (no fabrication of sample sizes, instrument names, or procedures) and Rule 6 (honest reporting of methodological limitations).

### Writing Quality Check (Shared)

**Apply during self-review:** `shared/writing-quality-check.md`

Methods sections have naturally lower burstiness (procedural prose tends toward uniform sentence length). This is acceptable — do not force artificial variation in procedural descriptions.

### Style Calibration (Shared)

If `layer1-researcher/writing-calibration/style-profile.yaml` exists, apply the author's voice as a soft guide. Methods sections are typically the most constrained by convention — apply style profile cautiously, prioritizing discipline norms (see style-calibration-protocol.md Priority System).

### Grounding Policy

During writing, strictly observe this priority:
1. **Layer 3 is primary** — all methodology descriptions must connect to `overview.md` (research design, participants, procedures) and `claims.yaml` (measurement validity evidence)
2. **Layer 2 is supportive** — use `field-summary.md` and Layer 2 method nodes for paradigm context, standard procedures in the field, and methodological norms
3. **External knowledge is minimal** — do NOT introduce instruments, procedures, or analytical approaches not in the KB
4. **Unsupported claims require user confirmation** — if a methodological detail cannot be grounded in existing KB data, flag it: "⚠️ UNSUPPORTED: [detail]. I can't find this in the KB. Can you provide the information?"
5. **Precise numbers only** — never estimate or approximate sample sizes, alpha levels, reliabilities, or procedural details. If not in the KB, ask.

### Data Sources in KB Context

Load from the active project folder:

1. **Project overview** (`overview.md`) — Research design, participants, procedures, ethical approvals, and expected contributions. This is the primary source for the Methods section.

2. **Claims** (`claims.yaml`) — Measurement instrument descriptions, validity/reliability evidence from prior studies. Use to ground "Measures" subsection descriptions.

3. **Papers reference** (`papers-reference.md`) — Source papers for methodological citations (instrument validation papers, procedural precedents).

4. **Layer 2 methods** — Methodological paradigms, standard procedures in the field. Use to contextualize design choices (e.g., "consistent with standard developmental assessment protocols").

5. **Layer 1 rules**:
   - `rules/methodological-preferences.md` — Researcher's preferred approaches and what they consider acceptable trade-offs
   - `rules/writing-style.md` — Writing tone and structure preferences

---

## Overview: The Full Workflow

```
Phase 1: GATHER DESIGN    → Read overview.md and user input, extract all methodology details
Phase 2: CONFIRM DETAILS  → Present extracted methodology to user, fill gaps
Phase 3: OUTLINE           → Generate paragraph-level outline organized by subsections
Phase 4: DRAFT             → Write one paragraph at a time, user confirms each
Phase 5: COMPILE           → Assemble full Methods section, final review, generate .docx
```

Each phase involves the user. No phase proceeds without user confirmation.

---

## Phase 1 — Gather Research Design Details

### 1a. Read Available Sources

In KB context, read `overview.md` first. Extract:
- Research design type (experimental, quasi-experimental, correlational, qualitative, mixed)
- Participants (population, sample size, recruitment, demographics, inclusion/exclusion criteria)
- Measures/instruments (names, constructs measured, reliability/validity evidence)
- Procedures (step-by-step protocol, timeline, ethical approval)
- Data analysis plan (statistical methods, software, significance criteria)

Outside KB context, ask the user to provide or describe their research design.

### 1b. Identify Gaps

After reading available sources, identify any standard methodology details that are missing:

**Participants gaps:** sample size justification (power analysis?), attrition rates, demographic breakdown
**Measures gaps:** internal consistency for this study, scoring procedures, adaptation details
**Procedures gaps:** randomization method, blinding, timeline specifics, IRB/ethics approval number
**Analysis gaps:** assumption checks planned, missing data handling, effect size reporting

### 1c. Present and Confirm

> **Here's the methodology I've gathered:**
>
> **Design:** [type]
> **Participants:** [summary]
> **Measures:** [list with constructs]
> **Procedures:** [overview]
> **Analysis:** [planned methods]
>
> **Gaps I've identified:**
> - [gap 1]
> - [gap 2]
>
> **Can you fill these gaps, or should I note them as limitations?**

Wait for user confirmation before proceeding.

---

## Phase 2 — Confirm Subsection Organization

### 2a. Propose Subsection Structure

Standard Methods subsections (adapt to discipline conventions):

1. **Participants** (or "Sample" / "Subjects") — who, how many, how recruited, demographics
2. **Measures** (or "Instruments" / "Materials") — what was measured, with what tools, validity evidence
3. **Procedures** — what happened step by step, including ethical approvals
4. **Data Analysis** (or "Analytical Strategy") — how data was analyzed, what tests, what software

For qualitative or mixed-methods studies, adapt: "Data Collection" instead of "Measures," "Trustworthiness" or "Rigor" subsection, etc.

### 2b. Confirm with User

> **I propose organizing the Methods into these subsections:**
>
> 1. Participants ([N] participants, [brief])
> 2. Measures ([list of instruments])
> 3. Procedures ([brief overview])
> 4. Data Analysis ([methods])
>
> **Would you like to adjust this structure?**

Wait for confirmation.

---

## Phase 3 — Generate Outline

### 3a. Build Paragraph-Level Outline

For each subsection, generate:
- Paragraph topic (what this paragraph covers)
- Key details to include (specific numbers, instrument names, procedures)
- Citations needed (from KB papers-reference.md or claims.yaml)
- Any grounding concerns (details not in KB — flagged)

### 3b. Present Outline to User

Present the full outline with topic sentences. The user can reorder, add, remove, or modify paragraphs before drafting begins.

Wait for confirmation.

---

## Phase 4 — Draft Paragraphs

### 4a. Write One Paragraph at a Time

For each paragraph in the approved outline:

1. **Draft** the paragraph following:
   - Evidence integrity rules (no fabricated details)
   - Writing quality check (but accept lower burstiness for procedural prose)
   - Style calibration (if profile exists)
   - APA 7 or target journal conventions for Methods

2. **Present** the draft paragraph to the user

3. **Wait for feedback** before moving to the next paragraph

### 4b. Methods-Specific Writing Guidelines

- **Be precise**: exact sample sizes, exact instrument names, exact statistical tests
- **Be replicable**: another researcher should be able to reproduce the study from this description
- **Use past tense**: Methods describe what was done
- **Cite instruments**: first use of any instrument/measure should include the original validation citation
- **Acknowledge limitations**: ethical constraints, recruitment challenges, instrument adaptations
- **Avoid justifying too much**: state what you did and why briefly; save extended justification for Discussion

### 4c. Citation Handling

For measurement instruments:
- Cite the original developer: "The XYZ Scale (Author, Year) measures..."
- If adapted, cite both: "An adapted version of the XYZ Scale (Author, Year; adapted by Author, Year)..."
- Include reliability for this study's sample: "Internal consistency was acceptable (α = .XX)"

For analytical methods:
- Cite software if non-standard: "Analyses were conducted in R (R Core Team, Year) using the lme4 package (Bates et al., Year)"
- Cite the analytical approach if specialized: "Following the procedure outlined by Author (Year)..."

---

## Phase 5 — Compile and Review

### 5a. Assemble Full Methods Section

Combine all drafted paragraphs into the complete Methods section.

### 5b. Self-Review Checklist

Before presenting to the user:
- [ ] All sample sizes match across subsections
- [ ] Every instrument is cited on first mention
- [ ] Procedures are in chronological order
- [ ] Analysis plan matches the research questions from overview.md
- [ ] No details fabricated or estimated — everything traces to user input or KB
- [ ] Writing quality check passed (term warnings, punctuation, structure)

### 5c. Generate .docx

Use the docx skill to produce a formatted Methods section document.

> **Your Methods section is ready.** [N] paragraphs across [N] subsections, [word count] words.
>
> [View your Methods section](link)

### 5d. Update Writing State (KB context only)

If `{project}/writing-state.yaml` exists, update the Methods entry:
```yaml
methods:
  status: draft
  word_count: [N]
  last_modified: [date]
  subsections: [list]
```

---

## Common Failure Modes to Avoid

- **Fabricating sample sizes or demographics**: If the user hasn't provided exact numbers, ASK. Never estimate.
- **Generic instrument descriptions**: "A questionnaire was used to measure X" — name the instrument, cite it, report reliability.
- **Procedures out of order**: Present steps chronologically as experienced by participants.
- **Over-explaining standard methods**: "A paired-samples t-test was used" needs no explanation. Novel or unusual methods need more context.
- **Missing ethical approval**: Always include IRB/ethics committee approval statement, or flag its absence.
- **Analysis plan misaligned with RQs**: Every research question should map to a specific analysis. Flag orphaned RQs or orphaned analyses.
