---
name: peer-reviewer
description: "KB-aware multi-perspective peer review simulation for manuscripts and grant proposals. 7-agent architecture: field_analyst + EIC + 3 peer reviewers (methodology, domain, perspective) + Devil's Advocate + editorial_synthesizer. 7 modes: full, re-review, quick, methodology-focus, guided, calibration, grant-review. When KB is active, draws on Layer 2 for reviewer persona configuration, Layer 1 for method evaluation context, Layer 3 for competing explanations and evidence. Produces review reports, editorial decisions, and revision roadmaps. Triggers on: review paper, peer review, review my paper, critique paper, simulate review, review my grant, quick review, re-review, check methodology, 審查論文, 同儕審查, 審查我的計畫."
metadata:
  version: "1.0.0"
  created: "2026-05-20"
  updated: "2026-05-20"
  absorbed_from: "academic-paper-reviewer v1.9.0"
  depends_on: "none"
  status: active
---

# Peer Reviewer

A KB-aware multi-perspective peer review simulation. Simulates a complete journal peer review process (or grant panel review) with 7 agents producing independent assessments, an editorial synthesis, and a revision roadmap.

**Absorbed from:** `academic-paper-reviewer` (academic-pipeline module), adapted with KB integration and grant-review mode. The original 7-agent architecture, 6 modes, and iron rules are preserved. See `_reference/academic-paper-reviewer/` for the original.

---

## Trigger Conditions

### Trigger Keywords

**English:** review paper, peer review, manuscript review, referee report, review my paper, critique paper, simulate review, editorial review, review my grant, review my proposal, check methodology, quick review, re-review, verify revisions, calibrate reviewer

**中文:** 審查論文, 同儕審查, 稿件審查, 審稿報告, 審查我的論文, 批評論文, 模擬審查, 編輯審查, 審查我的計畫, 檢查方法論, 快速審查, 重新審查

### Auto-Activation Conditions

This skill should activate when:
1. **User asks to review a paper or grant proposal**
2. **paper-writer delegates** the peer review stage (Stage 9 or 11)
3. **grant-writer delegates** the review stage (Phase 10)
4. **User wants to evaluate methodology** of their own or someone else's work
5. **User wants to verify revisions** against prior review comments

### Does NOT Trigger

| Scenario | Use Instead |
|----------|-------------|
| User wants to WRITE a paper (not review one) | paper-writer or section writers |
| User wants to WRITE a grant proposal | grant-writer |
| User wants to READ and understand a paper | paper-deep-reader or paper-reader |
| User wants to SEARCH for papers | article-search |
| User wants citation/data verification only | Use integrity-verification.md directly |
| User wants to REVISE their paper (has review comments) | paper-writer (Stage 10) |

---

## Agent Team (7 Agents)

| # | Agent | Role | Phase |
|---|-------|------|-------|
| 1 | **field_analyst** | Analyzes the paper's field, dynamically configures 5 reviewer identities | Phase 0 |
| 2 | **eic** | Editor-in-Chief — journal/panel fit, originality, overall quality | Phase 1 |
| 3 | **methodology_reviewer** | Peer Reviewer 1 — research design, statistical validity, reproducibility | Phase 1 |
| 4 | **domain_reviewer** | Peer Reviewer 2 — literature coverage, theoretical framework, domain contribution | Phase 1 |
| 5 | **perspective_reviewer** | Peer Reviewer 3 — cross-disciplinary connections, practical impact | Phase 1 |
| 6 | **devils_advocate** | Devil's Advocate — core argument challenges, logical fallacy detection, strongest counter-arguments | Phase 1 |
| 7 | **editorial_synthesizer** | Synthesizes all reviews, identifies consensus/disagreements, makes editorial decision | Phase 2 |

For detailed agent persona definitions, see `_reference/academic-paper-reviewer/agents/` (archival reference — this skill's agent table above is self-contained for operation).

---

## Knowledge Base Integration

### Phase 0 Enhancement: Field Analyst + Layer 2

When a KB project is active, `field_analyst` reads `layer2-field/field-summary.md` to inform reviewer persona configuration:
- Uses the structured field knowledge graph for accurate discipline identification
- Draws on Layer 2 concepts, methods, and theoretical constraints for reviewer expertise matching
- Replaces the current approach where domain expertise is inferred from the paper alone

### Phase 1 Enhancement: Reviewer Agents + KB Layers

**methodology_reviewer + Layer 1:**
- Reads `layer1-researcher/rules/method-evaluation.md` (if it exists) to understand what the researcher considers methodological dealbreakers vs. acceptable trade-offs
- This doesn't lower standards — it contextualizes the review (e.g., if the researcher has documented reasons for preferring certain designs)

**domain_reviewer + Layer 2:**
- Reads Layer 2 concepts and field intelligence (GAPs, open questions, theoretical constraints)
- Assesses whether the paper addresses known field gaps
- Checks if the paper positions itself correctly within the field's conceptual landscape
- Verifies literature coverage against the KB's paper collection

**devils_advocate + Layer 3:**
- Reads `competing-explanations.md` and `arguments.yaml` counterarguments from the active project
- Verifies that known counter-arguments are adequately addressed in the paper
- The KB already tracks competing explanations — the Devil's Advocate should verify they're handled, not rediscover them from scratch

### Phase 2 Enhancement: Integrity Cross-Check

After synthesis, cross-reference flagged citation concerns with `integrity-log.yaml`:
- If the integrity checker already verified a reference, don't re-flag it
- If the integrity checker flagged an issue that wasn't resolved, escalate it in the editorial decision

### Review Output to KB

Save the editorial decision and revision roadmap to `{project}/reviews/`:
```
{project}/reviews/round-N/
  editorial-decision.md
  revision-roadmap.md
  review-methodology.md
  review-domain.md
  review-perspective.md
  review-devils-advocate.md
  review-eic.md
```

This enables paper-writer to consume them during the revision stage.

---

## Orchestration Workflow

```
Phase 0: FIELD ANALYSIS & PERSONA CONFIGURATION
  → field_analyst reads paper + KB Layer 2
  → Generates 5 Reviewer Configuration Cards
  → Presents to user for confirmation (adjustable)

Phase 1: PARALLEL MULTI-PERSPECTIVE REVIEW
  → 5 reviewers independently assess the manuscript
  → Each produces a structured review report
  → IRON RULE: reviewers do NOT cross-reference each other

Phase 2: EDITORIAL SYNTHESIS & DECISION
  → editorial_synthesizer consolidates 5 reports
  → Identifies consensus vs. disagreement
  → Produces Editorial Decision + Revision Roadmap
  → IRON RULE: synthesizer cannot fabricate comments not in Phase 1 reports
  → IRON RULE: if Devil's Advocate finds CRITICAL issues, decision cannot be Accept

Phase 2.5: REVISION COACHING (optional, only if Decision ≠ Accept)
  → EIC guides user through Socratic dialogue
  → Produces user's self-formulated revision strategy
  → Reprioritized Revision Roadmap
  → User can skip with "just fix it"
```

### Iron Rules (Preserved from Original)

1. **5 reviewers review independently**, without cross-referencing each other
2. **Synthesizer cannot fabricate** review comments; must trace to specific Phase 1 reports
3. **If Devil's Advocate finds CRITICAL issues**, the Editorial Decision cannot be Accept
4. **READ-ONLY CONSTRAINT**: Reviewers MUST NOT modify the submitted manuscript. All output is separate documents. The reviewer examines — it never rewrites.

---

## Operational Modes (7 Modes)

| Mode | Trigger | Agents | Output |
|------|---------|--------|--------|
| `full` | Default / "full review" | All 7 | 5 review reports + Editorial Decision + Revision Roadmap |
| `re-review` | "verification review" / "check revisions" | field_analyst + eic + editorial_synthesizer | Revision response checklist + residual issues + new Decision |
| `quick` | "quick review" | field_analyst + eic | EIC quick assessment + key issues list |
| `methodology-focus` | "check methodology" | field_analyst + eic + methodology_reviewer | In-depth methodology review report |
| `guided` | "guide me" / "walk me through" | All + Socratic dialogue | Socratic issue-by-issue guided review |
| `calibration` | "calibrate reviewer" / "measure accuracy" | All 7, 5x per gold paper | Calibration Report: FNR/FPR/balanced accuracy |
| **`grant-review`** | **"review my grant" / "review my proposal"** | **All 7 with adapted criteria** | **5 review reports + Panel Decision + Revision Suggestions** |

### Mode Selection Logic

```
"Review this paper"                       → full
"Give me a quick look at this paper"      → quick
"Help me check the methodology"           → methodology-focus
"Guide me to improve this paper"          → guided
"Verification review" / "Check revisions" → re-review
"How accurate is your review scoring?"    → calibration
"Review my grant proposal"                → grant-review
```

---

## Grant-Review Mode (NEW)

Adapts the review criteria for grant proposals instead of manuscripts:

| Agent | Manuscript Criteria | Grant Criteria |
|-------|-------------------|----------------|
| **eic** | Journal fit, originality, overall quality | Significance, innovation, feasibility, agency fit |
| **methodology_reviewer** | Design rigor, statistical validity | Design rigor, timeline realism, budget-method alignment, power analysis |
| **domain_reviewer** | Literature coverage, theoretical framework | Literature coverage, theoretical grounding, preliminary data strength |
| **perspective_reviewer** | Cross-disciplinary connections, practical impact | Broader impact, interdisciplinary potential, policy relevance |
| **devils_advocate** | Core argument challenges, logical fallacies | Fatal flaws, unfunded mandate risks, scope creep, feasibility challenges |
| **editorial_synthesizer** | Editorial decision (Accept/Revise/Reject) | Panel decision (Fund/Revise/Decline) with priority score |

### Grant-Review KB Integration

In grant-review mode with KB active:
- **Layer 1 `my-publications/`** — verify that preliminary data claims in the proposal match the researcher's actual published work
- **Layer 2 field intelligence** — check whether the proposal addresses field-recognized gaps and aligns with current research priorities
- **Layer 3 claims** — verify that significance statements trace to actual evidence in the KB

---

## Review Report Format (Per Reviewer)

Each reviewer produces a structured report:

```markdown
# [Reviewer Role] Review Report

## Reviewer Identity
- Name: [dynamically configured persona]
- Expertise: [relevant areas]
- Review perspective: [what this reviewer focuses on]

## Overall Assessment
[2-3 sentence summary]

## Strengths
1. [Specific strength with evidence from the paper]
2. ...

## Weaknesses / Concerns
1. [Specific concern with evidence and suggestion]
   - Severity: CRITICAL / MAJOR / MINOR
   - Location: [section/page]
2. ...

## Detailed Comments
[Section-by-section or theme-by-theme detailed feedback]

## Recommendation
[Accept / Minor Revisions / Major Revisions / Reject]
[Confidence level: High / Medium / Low]
```

---

## Editorial Decision Package

```markdown
# Editorial Decision

## Decision: [Accept / Minor Revisions / Major Revisions / Reject]

## Consensus Summary
[Where reviewers agree]

## Disagreements
[Where reviewers disagree, with arbitration]

## Devil's Advocate Flags
[CRITICAL issues that prevent Accept, if any]

## Revision Roadmap (if not Accept)

### Must Address (from consensus)
1. [Issue] — Source: [which reviewer(s)] — Priority: HIGH
2. ...

### Strongly Recommended
1. [Issue] — Source: [which reviewer(s)] — Priority: MEDIUM
2. ...

### Nice to Have
1. [Issue] — Source: [which reviewer(s)] — Priority: LOW
2. ...
```

---

## Standalone Use

peer-reviewer is independently callable. Users can invoke it directly without going through paper-writer or grant-writer:

```
"Review this paper" → user uploads/pastes a manuscript → full review
"Review my grant proposal" → user uploads/pastes a proposal → grant-review
"Quick review of this draft" → quick assessment
```

When used standalone without a KB project, all KB enhancement steps are skipped — the review operates purely from the submitted document, matching the original academic-paper-reviewer behavior.

---

## Common Failure Modes to Avoid

- **Reviewers cross-referencing each other**: Each reviewer MUST assess independently. The synthesizer handles integration.
- **Fabricated review comments**: Every comment in the editorial synthesis must trace to a specific reviewer's report.
- **Accepting papers with CRITICAL Devil's Advocate issues**: The iron rule is absolute.
- **Modifying the manuscript**: Reviewers examine, they never rewrite. All output is separate documents.
- **Generic review comments**: "The methodology could be improved" is not a review comment. Name the specific issue, cite the location, suggest the fix.
- **Ignoring KB evidence**: When KB is active, reviewers should leverage it — not ignore the accumulated knowledge and rediscover everything from scratch.
- **Over-relying on KB**: KB context informs the revie