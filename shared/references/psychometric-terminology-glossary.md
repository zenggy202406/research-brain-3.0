# Psychometric Terminology Glossary

> **Origin:** Adapted from academic-research-skills `shared/references/psychometric_terminology_glossary.md`  
> **Consumers:** method-writer (when paper involves Likert/rating-scale instruments), grant-writer (when proposal includes survey design)

## Why This Exists

Two recurring failures in instrument design pass casual review but surface only at scale validation: (a) items labelled "reverse-coded" that are actually contrast items measuring a different construct, and (b) acquiescence- and recall-bias mitigations that look correct but do not operate. This glossary defines the distinctions any survey-design skill must respect.

---

## True Reverse-Coded Item vs. Contrast Item

These look identical to a casual reader but are distinct instrument-design tools. Conflating them invalidates the construct.

### True Reverse-Coded Item

A negatively-keyed statement of the **same construct** along the **same Likert dimension**. After numeric reversal, it contributes to the same scale score as positively-keyed items.

**Necessary conditions:**
- **Same construct:** if the positive item probes "perceived institutional support," the reverse item probes its absence — not a different construct
- **Same dimension:** agreement-disagreement remains the response axis
- **Reverse-scoring is valid:** high-construct respondents give high agreement on positive items and low agreement on the reverse item

**Correct example pair** (construct: perceived institutional support):
- Positive: "My institution provides the resources I need to do my work well."
- True reverse: "My institution leaves me without the resources I need to do my work."

### Contrast Item

A statement that probes a **different construct** (or different dimension). Included to measure discriminant validity or a related-but-distinct construct.

**Why it is not reverse-coding:**
- Its score should NOT be combined with the focal scale's score
- Reverse-scoring it produces a meaningless number
- Treating it as reverse-coded dilutes the focal scale's reliability

**Example contrast** (NOT a reverse-coded support item):
- "I find my work intrinsically meaningful." — probes intrinsic motivation, not institutional support

### The Construct-Equivalence Test

For every item labelled "reverse-coded," produce a one-line justification:

> "Item X is true reverse-coded relative to focal items Y because it probes the same construct ([name]) on the same Likert dimension ([dimension]). It is not a contrast item probing a related construct."

If that justification cannot be written without slipping into a different construct, the item is a **contrast item** — move it to its own scale or remove it.

---

## Acquiescence-Bias Mitigation

**The bias:** Respondents systematically agree with statements regardless of content. Pure-positive scales over-estimate construct standing.

**Standard mitigation:** Mix positive and true-reverse-coded items so an acquiescing respondent cannot maximise scale score by agreeing throughout.

**The failure mode:** "Pseudo-reverse" items that look reverse-coded but are contrast items, leaving the scale effectively pure-positive. This is worse than no mitigation — it gives the appearance of having addressed acquiescence while leaving it operative.

**Requirement:** Apply the construct-equivalence test to every reverse-coded item. A scale with no surviving true reverse-coded items after this filter has not mitigated acquiescence bias and needs redesign before pilot.

---

## Recall-Bias Mitigation

**The bias:** Respondents misremember timing or details of past events. Two failure modes:

1. **Calendar drift:** "In the last 12 months" without anchoring to a salient event produces noisy recall
2. **Telescoping:** Memorable events get pulled forward in time, inflating recent-period rates

**Standard mitigation:** Event-anchored phrasing — anchor the recall window to a salient, datable event.

**Correct** (event-anchored):
> "Thinking about the period before your institution announced the merger in [month-year], how often did you experience X?"

**Wrong** (calendar-only, no anchor):
> "In the last 12 months, how often did X occur?"

**Requirement:** Default retrospective items to event-anchored phrasing. Calendar-anchored phrasing is only acceptable when the entire sample shares a common event date and that date is named in the item.

---

## Quick Decision Table

| Design choice | Operational test | Failure flag |
|---|---|---|
| Item is reverse-coded | Construct-equivalence justification holds | Pseudo-reverse (contrast item mislabeled) |
| Acquiescence mitigated | ≥1 true reverse-coded item per scale, all pass construct-equivalence test | Pure-positive scale or pseudo-reverse mitigation |
| Recall-bias mitigated | Item anchors recall to a salient shared event | Calendar-anchored without shared event date |
