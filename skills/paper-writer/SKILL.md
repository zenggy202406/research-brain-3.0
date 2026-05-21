---
name: paper-writer
description: "KB-native orchestrator that coordinates all section writers into a complete research paper. Manages the full lifecycle: Plan → Introduction → Literature Review → Methods → Results → Discussion → Abstract → Integrity Check → Peer Review → Revise → Re-Review → Final Integrity → Format. Delegates each writing stage to the corresponding section writer, integrity verification to the shared protocol, and peer review to peer-reviewer. Tracks writing state in the KB project. Triggers on: write paper, write my paper, full paper, assemble paper, paper from my KB, put my paper together, complete manuscript, 寫論文, 完整論文, 組裝論文."
metadata:
  version: "1.0.0"
  created: "2026-05-20"
  updated: "2026-05-20"
  depends_on: "intro-writer, lit-review-generator, method-writer, discussion-writer, peer-reviewer, docx"
  status: active
---

# Paper Writer

A lightweight KB-native orchestrator that coordinates all section writers into a complete research paper. Unlike monolithic writing pipelines, paper-writer delegates each section to a specialized skill while managing state, quality gates, and the review-revise cycle.

---

## Trigger Conditions

### Trigger Keywords

**English:** write paper, write my paper, full paper, assemble paper, paper from my KB, put my paper together, complete manuscript, write a complete paper, draft the full paper, I want to write a paper, help me write a paper, start writing my paper

**中文:** 寫論文, 完整論文, 組裝論文, 撰寫論文, 幫我寫論文, 開始寫論文, 完成手稿

### Auto-Activation Conditions

This skill should activate when:
1. **User wants a complete research paper** (not just one section)
2. **User has a KB project** with enough material to write from (papers read, claims extracted, arguments built)
3. **User says "next section"** while in an active paper-writer session
4. **User wants to assemble** already-drafted sections into a unified paper

### Does NOT Trigger

| Scenario | Use Instead |
|----------|-------------|
| User wants only one section (Introduction, Methods, etc.) | The specific section writer |
| User wants a grant proposal | grant-writer |
| User wants to review an existing paper (not write one) | peer-reviewer |
| User wants a standalone literature review | lit-review-generator |
| User wants to research a topic (not write yet) | article-search + paper pipeline |
| User wants to evaluate their existing draft | peer-reviewer |

---

## Knowledge Base Integration

### Required KB State

paper-writer requires a KB project with:
- `overview.md` — research questions, aims, significance (minimum)
- At least some papers processed through the paper pipeline (claims, arguments)

If the project is too thin (no claims, no arguments), paper-writer should advise the user to build their evidence base first via the paper pipeline before attempting to write.

### Writing State Tracking

paper-writer creates and maintains `{project}/writing-state.yaml`:

```yaml
paper_title: "[from overview.md]"
target_journal: "[user-specified or TBD]"
citation_format: "APA7"  # or as specified
started: "YYYY-MM-DD"
last_updated: "YYYY-MM-DD"
current_stage: "plan"  # plan | intro | lit-review | methods | results | discussion | abstract | integrity-1 | review | revise | re-review | integrity-2 | format
sections:
  introduction:
    status: pending  # pending | in_progress | draft | reviewed | revised | final
    word_count: 0
    last_modified: null
  literature_review:
    status: pending
    word_count: 0
    last_modified: null
  methods:
    status: pending
    word_count: 0
    last_modified: null
  results:
    status: pending
    word_count: 0
    last_modified: null
  discussion:
    status: pending
    word_count: 0
    last_modified: null
  abstract:
    status: pending
    word_count: 0
    last_modified: null
reviews:
  round_1:
    date: null
    verdict: null
    roadmap_path: null
  round_2:
    date: null
    verdict: null
integrity:
  pre_review:
    date: null
    verdict: null
  post_revision:
    date: null
    verdict: null
```

### Shared Resources

All section writers use these shared resources from `shared/`:
- `evidence-integrity-rules.md` — mandatory for all writing phases
- `writing-quality-check.md` — applied during self-review of every section
- `style-calibration-protocol.md` — author voice (soft guide)
- `integrity-verification.md` — citation/data verification protocol

---

## The Full Pipeline

```
Stage 1:  PLAN              → Confirm scope, structure, target journal
Stage 2:  INTRODUCTION      → Delegate to intro-writer
Stage 3:  LITERATURE REVIEW → Delegate to lit-review-generator
Stage 4:  METHODS           → Delegate to method-writer
Stage 5:  RESULTS           → User provides or co-write
Stage 6:  DISCUSSION        → Delegate to discussion-writer
Stage 7:  ABSTRACT          → Generate from completed sections
Stage 8:  INTEGRITY CHECK 1 → Run integrity-verification.md (Mode 1: Initial)
Stage 9:  PEER REVIEW       → Delegate to peer-reviewer (full mode)
Stage 10: REVISE            → Re-invoke section writers with review comments
Stage 11: RE-REVIEW         → Delegate to peer-reviewer (re-review mode), if needed
Stage 12: INTEGRITY CHECK 2 → Run integrity-verification.md (Mode 2: Final)
Stage 13: FORMAT            → Assemble and format final document
```

### Checkpoint System

Between every stage, paper-writer pauses and presents a checkpoint to the user:

> **Stage [N] complete: [stage name]**
> - Summary: [what was accomplished]
> - Word count: [running total]
> - Next: [what happens next]
>
> **Ready to proceed?**

The user can:
- Proceed to the next stage
- Go back and revise the current stage
- Skip a stage (with a note in writing-state.yaml)
- Pause and resume later (writing-state.yaml preserves progress)

---

## Stage 1 — Plan

### 1a. Read Project State

Read from KB:
- `overview.md` — RQs, aims, significance, methodology overview
- `claims.yaml` — how many claims, which papers they come from
- `arguments.yaml` — how many arguments, their structure
- `papers-reference.md` — the paper collection
- `writing-state.yaml` — if resuming, pick up where we left off

### 1b. Assess Readiness

Check whether the project has sufficient material:
- **Ready**: Has RQs, has claims from multiple papers, has at least some arguments
- **Partially ready**: Has RQs and some papers but few claims — suggest completing deep reading first
- **Not ready**: No RQs, no claims — redirect to `kb` for project setup

### 1c. Confirm Paper Configuration

Ask the user:
- Target journal or venue (affects formatting, length, style)
- Citation format (APA 7 default, or as specified)
- Approximate target word count
- Any sections already drafted (skip those stages)
- Any special requirements (specific section ordering, formatting guidelines)

### 1d. Generate Paper Outline

Based on overview.md and arguments.yaml, propose:
- Section order (standard IMRAD or custom)
- Approximate word allocation per section
- Key arguments/themes for each section

Present to user for confirmation.

---

## Stage 2 — Introduction

Delegate to **intro-writer**. Pass:
- The paper outline (from Stage 1)
- Target journal/venue
- Citation format
- Any user preferences for the introduction

When intro-writer completes, update `writing-state.yaml`.

---

## Stage 3 — Literature Review

Delegate to **lit-review-generator**. Pass:
- The paper outline
- Papers already cited in the Introduction (avoid redundancy)
- Target word count for this section

When complete, update `writing-state.yaml`.

---

## Stage 4 — Methods

Delegate to **method-writer**. Pass:
- Research design from overview.md
- Target journal conventions for Methods formatting

When complete, update `writing-state.yaml`.

---

## Stage 5 — Results

The Results section is typically the most data-specific and least suited to AI generation without the actual data. paper-writer handles this differently:

**Option A: User provides the Results section** (preferred)
- Ask the user to paste or upload their Results
- Review for consistency with the Methods section
- Light editing for style consistency with other sections

**Option B: Co-write with user guidance**
- User provides statistical output, tables, and figures
- paper-writer structures the prose around the data
- Every number must come from the user — no estimation or fabrication

**Option C: Skip** — user will write Results independently and return

Update `writing-state.yaml`.

---

## Stage 6 — Discussion

Delegate to **discussion-writer**. Pass:
- The Results section (from Stage 5)
- Research questions (from overview.md)
- Papers already cited in earlier sections

When complete, update `writing-state.yaml`.

---

## Stage 7 — Abstract

Generate the Abstract from the completed sections:

1. **Read all completed sections** to identify:
   - Background (1-2 sentences from Introduction)
   - Purpose/RQs (from overview.md)
   - Methods (1-2 sentences from Methods)
   - Key findings (from Results)
   - Implications (from Discussion)

2. **Draft the abstract** following target journal word limits (typically 150-300 words)

3. **Present to user** for confirmation

4. **Apply writing quality check** — the Abstract should have moderate burstiness (factual, steady pace)

---

## Stage 8 — Integrity Check 1 (Pre-Review)

Run the integrity verification protocol (`shared/integrity-verification.md`) in **Mode 1: Initial Verification**.

This checks:
- All references exist and are bibliographically accurate
- Citation context is accurate (30%+ spot-check)
- Statistical data is internally consistent
- Originality check (30%+ sampling)
- Claim verification (30% sampling)

**If PASS**: proceed to Stage 9
**If FAIL**: produce correction list → fix → re-verify → must PASS before Stage 9

Save results to `{project}/integrity-log.yaml`.

---

## Stage 9 — Peer Review

Delegate to **peer-reviewer** in **full review mode**. Pass:
- The assembled manuscript
- Target journal/venue (informs reviewer expectations)

peer-reviewer produces:
- 5 review reports (EIC + 3 peers + Devil's Advocate)
- Editorial decision (Accept / Minor Revisions / Major Revisions / Reject)
- Revision roadmap

Save to `{project}/reviews/round-1/`.

**If Accept**: skip to Stage 12
**If Revisions**: proceed to Stage 10
**If Reject**: present findings to user, discuss whether to revise or pivot

---

## Stage 10 — Revise

### 10a. Read the Revision Roadmap

Load the revision roadmap from peer-reviewer. Identify:
- Which sections need changes
- Specific comments per section
- Priority of changes (must-address vs. nice-to-have)

### 10b. Confirm Revision Strategy

Present the revision plan to the user:
> **Peer review suggests these revisions:**
>
> **Must address:**
> - [section]: [issue] — proposed fix: [approach]
>
> **Recommended:**
> - [section]: [issue] — proposed fix: [approach]
>
> **Do you agree with this revision plan? Any changes?**

### 10c. Re-invoke Section Writers

For each section needing revision, re-invoke the corresponding section writer with:
- The original section text
- The specific review comments
- The agreed revision strategy

Update `writing-state.yaml` after each section is revised.

### 10d. Generate Response Letter

Draft a point-by-point response letter addressing each reviewer comment:
- What was changed
- Where in the manuscript
- If a suggestion was not followed, explain why

---

## Stage 11 — Re-Review (if needed)

If the editorial decision was "Major Revisions," delegate to **peer-reviewer** in **re-review mode**:
- Pass the revised manuscript + revision response letter
- peer-reviewer verifies that all flagged issues are addressed

Save to `{project}/reviews/round-2/`.

**If concerns remain**: return to Stage 10 for another revision round (max 2 rounds)
**If satisfied**: proceed to Stage 12

---

## Stage 12 — Integrity Check 2 (Post-Revision)

Run the integrity verification protocol in **Mode 2: Final Verification**:
- FRESH full verification of ALL references
- 100% citation context check
- 100% claim verification
- 50%+ originality check, with 100% on revised/new paragraphs

**Must PASS with zero issues to proceed.**

Save results to `{project}/integrity-log.yaml`.

---

## Stage 13 — Format and Deliver

### 13a. Assemble the Complete Paper

Combine all sections in order:
1. Title Page
2. Abstract
3. Introduction
4. Literature Review (if separate from Introduction)
5. Methods
6. Results
7. Discussion
8. References
9. Appendices (if any)

### 13b. Format for Target Journal

Use the docx skill to produce a formatted document:
- Apply target journal formatting guidelines
- Generate proper reference list in specified citation format
- Add page numbers, headers, and other required elements

### 13c. Generate Process Record (optional)

If the user wants documentation of the writing process:
- Stages completed and dates
- Review rounds and key changes
- Integrity check results

### 13d. Deliver

> **Your paper is complete.** [title], [total word count] words, [N] references.
>
> [View your paper](link)

Update `writing-state.yaml` with final status.

---

## Resuming an In-Progress Paper

When `writing-state.yaml` exists and `current_stage` is not "format":

1. Read the writing state
2. Present progress summary to user:
   > **Resuming your paper: [title]**
   > - Completed: [list of completed sections]
   > - Current stage: [stage name]
   > - Last updated: [date]
   >
   > **Continue from [stage name]?**
3. Allow the user to continue, go back, or restart a section

---

## Common Failure Modes to Avoid

- **Starting without sufficient KB material**: Check readiness first. A paper built on thin evidence will fail integrity checks.
- **Skipping checkpoints**: Every stage needs user confirmation. Never auto-proceed through the entire pipeline.
- **Inconsistency across sections**: After each section, briefly check for terminology and framing consistency with prior sections.
- **Orphaned references**: After assembly, run a ghost citation check (references cited but not listed, or listed but not cited).
- **Rushing through revision**: The revision stage is where papers improve most. Give each reviewer comment serious attention.
- **Results fabrication**: paper-writer NEVER generates results. It structures the prose around user-provided data.
