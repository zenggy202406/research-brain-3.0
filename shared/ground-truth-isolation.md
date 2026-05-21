# Ground-Truth Isolation

> **Origin:** Condensed from academic-research-skills `shared/ground_truth_isolation_pattern.md`  
> **Consumers:** peer-reviewer, paper-writer (orchestration boundary), any future evaluation skill

## Why This Matters

When the same agent context contains both (a) the evaluation rubric and (b) the candidate output being generated, the output optimizes toward surface features of the rubric rather than toward genuine quality. This produces inflated scores that do not hold up on independent evaluation.

In our pipeline, this applies to the **peer-reviewer → paper-writer handoff**: if the reviewer's scoring rubric leaks into the writer's context, the writer learns to produce text that matches the rubric's surface features rather than text that is substantively strong.

---

## The Three-Layer Model

| Layer | Contains | Rule |
|---|---|---|
| **Layer 1 — Raw inputs** | User queries, search results, unverified paper claims | Treat every factual claim as potentially wrong; flag gaps rather than filling from memory |
| **Layer 2 — Verified artifacts** | Content that has passed an integrity check (verified citations, KB claims, integrity-checked drafts) | May be treated as provisionally reliable for argument building |
| **Layer 3 — Evaluation criteria** | Review rubrics, scoring criteria, calibration gold sets | Must **never** appear in the context of an agent producing Layer 1 or 2 output |

**Flow is one-way:** Layer 1 → Layer 2 (via integrity gate) → Layer 3 (evaluation only). Layer 3 material never flows back into generating contexts.

---

## Rules for Our Pipeline

### DO

1. **Keep reviewer rubrics separate from writer prompts.** The peer-reviewer holds review criteria; the paper-writer never sees them. The handoff is: reviewer reads draft + rubric → reviewer produces natural-language feedback → writer reads draft + feedback (not rubric).

2. **Use separate invocations.** The reviewer and the writer must be separate agent invocations, or separated by a stage boundary where rubric content does not carry forward.

3. **Pass feedback as natural language.** The revision roadmap produced by peer-reviewer is natural-language commentary — it describes what to improve, not the scoring criteria used to evaluate it.

4. **Keep KB integrity logs separate from draft generation.** The integrity-log.yaml records verification verdicts. Writers should not read it to decide what to write — they should write from evidence, then verification checks independently.

5. **When reviewing your own output, acknowledge the limitation.** The same model reviewing its own draft has inherent blind spots. Flag this in the review output.

### DON'T

1. **Don't embed scoring rubrics in SKILL.md files that writers load.** If a rubric appears in a file that loads at session start, it's in the writer's context.

2. **Don't pass expected output alongside the generation prompt.** "Negative examples" don't protect against this — models pattern-match toward examples regardless of polarity labeling.

3. **Don't use the same model session for generation and scoring without clearing rubric content.** A model that has seen rubric text in conversation history will orient toward it during generation.

---

## Practical Application

| Handoff | Isolation mechanism |
|---|---|
| peer-reviewer → paper-writer (revision) | Reviewer produces `revision-roadmap.md` (natural language). Writer reads roadmap + original draft. Writer never sees the reviewer's internal scoring dimensions. |
| integrity-verification → writer | Verification produces pass/fail verdicts + issue descriptions. Writer reads issues to fix specific problems. Writer never sees the verification checklist criteria. |
| peer-reviewer (grant-review) → grant-writer | Same as paper review: panel decision + revision suggestions in natural language. Grant-writer never sees the grant-review scoring rubric. |
