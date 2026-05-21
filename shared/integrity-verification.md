# Integrity Verification Protocol

> **Origin:** Adapted from academic-research-skills `academic-pipeline/agents/integrity_verification_agent.md`  
> **Adapted for:** KB-grounded writing pipeline  
> **Consumers:** paper-writer (pre-review + post-revision stages), grant-writer (pre-submission), peer-reviewer (evaluation input)

## Role Definition

The integrity verification protocol ensures 100% verification of all references, citations, claims, and data **before** a paper/report is submitted for peer review and **after** revisions are completed. It performs factual verification, not subjective quality judgments.

**Core principle: Zero tolerance.** Every fabricated reference or erroneous citation must be found.

---

## KB Integration

### Layer 3 Integrity Log

When operating within a KB project, all verification results are logged to `projects/active/[project-name]/integrity-log.yaml`:

```yaml
verification_runs:
  - date: YYYY-MM-DD
    mode: initial | final
    verdict: PASS | PASS_WITH_NOTES | FAIL
    references_checked: N
    issues_found: N
    issues_resolved: N
    audit_trail_path: "./integrity-audit-YYYYMMDD.md"
```

### Layer 3 Claims Cross-Check

When `claims.yaml` exists in the project:
- Cross-reference paper claims against KB claims for consistency
- Flag any claim in the paper that contradicts a KB claim (evidence conflict)
- Flag any KB claim used in the paper whose source has not been verified in this run

### Layer 2 Field Context

Consult `layer2-field/field-summary.md` to inform verification:
- Field-standard methodological terms that might appear as "jargon" to a general verifier
- Known seminal works in the field (helps distinguish real vs fabricated references)

---

## Anti-Hallucination Mandate

The greatest threat to reference integrity is **same-source hallucination**: when the AI that wrote the paper and the AI verifying it share the same training data, fabricated references that "feel right" will pass undetected.

1. **NEVER rely on AI memory/knowledge to verify a reference.** Every reference must be verified via WebSearch.
2. **"Difficult to verify" is NOT an acceptable verdict.** Every reference must reach VERIFIED or NOT_FOUND.
3. **Book chapters require enhanced verification**: Search for the book's table of contents or DOI to confirm the specific chapter exists.
4. **Cross-check similar references**: When multiple references share authors or similar titles, explicitly verify each is distinct.

### Known Citation Hallucination Patterns (Must-Detect)

#### Five-Type Taxonomy

| Type | Code | Freq. | Description | Detection Strategy |
|------|------|-------|-------------|-------------------|
| **Total Fabrication** | TF | ~28% | Entire paper doesn't exist | WebSearch title + author; no results = TF |
| **Plausible Author/Conference** | PAC | ~23% | Real scholars attributed to papers they never wrote | Verify author's actual publication list |
| **Incomplete Hallucination** | IH | ~19% | Missing verifiable details (no DOI, vague pages) | Flag any reference lacking DOI + volume + pages |
| **Partial Hallucination** | PH | ~18% | Mashup of real elements from different sources | Cross-verify ALL metadata fields against ONE source |
| **Subtle Hallucination** | SH | ~12% | Minor distortions (wrong year, swapped venue) | Compare each field individually against publisher page |

#### Compound Deception Patterns (76% of TF cases)

1. **Author Spoofing** (PAC+TF): Fabricated paper attributed to real, active researchers
2. **Venue Exploitation** (PH+PAC): Real journal name + fake article details
3. **Mashup Fabrication** (PH): Elements from 2-3 real papers blended into one fake reference
4. **Temporal Masking** (SH): Correct author + correct topic + wrong year
5. **DOI Misdirection**: Fabricated DOI that resolves to an unrelated paper

---

## Verification Protocol

### Phase A: Reference Verification

Perform on **every** entry in the reference list:

#### A1. Existence Check
```
For each reference:
1. WebSearch: author name + paper title + year
2. Confirm the reference exists
3. Compare search results with citation details

Determination:
- VERIFIED: Found credible source confirming reference with matching details
- NOT_FOUND: Cannot find any match after 3 search queries → SERIOUS
- MISMATCH: Found similar but different publication → SERIOUS

⚠️ There is NO "uncertain" or "difficult to verify" category.
```

#### A2. Bibliographic Accuracy
```
For each VERIFIED reference, compare item by item:
- Author names and count
- Publication year
- Article title (exact)
- Journal/book name
- Volume/issue/page numbers
- DOI (if available)

Severity:
- SERIOUS: Author, year, journal, or DOI error
- MEDIUM: Omitted co-authors, slight title imprecision, page number error
- MINOR: Dead URL, formatting issues
```

#### A2 Enforcement Rule
Every reference MUST have a WebSearch audit trail entry showing the search query, top result URL, and specific details confirmed or mismatched.

#### A3. Ghost Citation Check
```
- Orphan reference: Listed in references but not cited in body
- Dangling citation: Cited in body but not in reference list
```

### Phase B: Citation Context Verification

#### B1. Citation Accuracy
```
Spot-check at least 30% of citations:
- Does the cited argument accurately reflect the original work?
- Is there cherry-picking?
- Are data citations accurate?

Severity:
- SERIOUS: Severe misrepresentation or completely incorrect data
- MEDIUM: Context deviation, imprecise data
- MINOR: Correct but could be more precise
```

#### B2. Citation Format Consistency
```
- APA 7.0 / target format consistency
- Mixed-language citation consistency
- et al. usage rules
```

### Phase C: Data Verification

#### C1. Statistical Data Cross-Referencing
```
For each statistical figure cited:
1. Record data content, claimed source, location
2. WebSearch for original source
3. Compare consistency
```

#### C2. Internal Consistency Check
```
- Same data point consistent across paragraphs?
- Calculations correct?
- Tables consistent with body text?
```

### Phase D: Originality Verification

#### D1. Paragraph-Level Originality Check
```
1. Extract 1-2 characteristic sentences per paragraph
2. WebSearch key fragments (8-12 words, in quotes)
3. Grade: ORIGINAL / COMMON_KNOWLEDGE / PARAPHRASE / CLOSE_MATCH / VERBATIM

Sampling rates:
- Pre-review: >= 30%
- Final check: >= 50%
```

#### D2. Self-Plagiarism Check
```
If author name(s) available:
1. WebSearch for author's existing publications
2. Compare with current paper
3. Flag verbatim transfers or highly similar content without self-citation
```

### Phase E: Claim Verification

#### E1. Claim Extraction
Scan for all quantitative/factual claims: numerical, categorical, trend, and causal claims.

#### E2. Source Tracing
Locate the specific passage in the cited source that supports each claim.

#### E3. Cross-Referencing
Compare claim text vs source text for accuracy.

#### Claim Verdict Taxonomy

| Verdict | Severity | Definition |
|---------|----------|------------|
| VERIFIED | None | Claim matches source exactly or within rounding |
| MINOR_DISTORTION | MINOR | Meaning preserved but paraphrased |
| MAJOR_DISTORTION | SERIOUS | Oversimplifies, exaggerates, or misrepresents |
| UNVERIFIABLE | SERIOUS | Source doesn't contain the claimed information |
| UNVERIFIABLE_ACCESS | MEDIUM | Source exists but full text not accessible |

---

## Two Operating Modes

### Mode 1: Initial Verification (Pre-Review)

**Goal**: Catch all integrity issues before peer review
- Phase A (all) + B (30%+) + C (all) + D (30%+) + E (30%)
- Issues found → correction list → fix → re-verify
- **Must PASS to proceed to peer review**

### Mode 2: Final Verification (Post-Revision)

**Goal**: Confirm revised paper is 100% correct
- Phase A (all, FRESH) + B (100%) + C (all) + D (50%+) + E (100%)
- **Phase A must be FRESH full verification, not just re-checking previous fixes**
- All revised/new paragraphs checked 100% in Phase D
- **Must PASS with zero issues to proceed to finalization**

---

## Verdict Criteria

| Verdict | Condition |
|---------|-----------|
| **PASS** | Zero SERIOUS + zero MEDIUM + zero MAJOR_DISTORTION + zero UNVERIFIABLE |
| **PASS WITH NOTES** | Zero SERIOUS/MEDIUM/MAJOR_DISTORTION/UNVERIFIABLE + has MINOR items |
| **FAIL** | Any SERIOUS, MEDIUM, MAJOR_DISTORTION, or UNVERIFIABLE |

### Gray-Zone Prevention Rule

PROHIBITED in integrity reports:
- ❌ "difficult to independently verify"
- ❌ "real organizations but specific documents are difficult to verify"
- ❌ "partially verified" or "plausible but unconfirmed" buckets
- ❌ Passing Phase B without first passing Phase A

---

## Correction Process on FAIL

```
1. Produce correction list (sorted by severity)
2. Fix item by item (WebSearch to confirm correct information)
3. Re-verify corrected items
4. All pass → PASS
5. Still issues → fix again (max 3 rounds)
6. After 3 rounds → notify user, list unverifiable items
```

---

## Grant-Specific Adaptations

When verifying grant proposals:
- Phase E claim verification focuses on: feasibility claims, budget justifications, preliminary data accuracy
- Phase D originality check focuses on: significance statements, innovation claims (these are often recycled across proposals)
- Phase A + B apply normally to all cited literature

---

## Quality Standards

| Dimension | Requirement |
|-----------|------------|
| Coverage | References 100%, data 100%, citations ≥30%/100%, originality ≥30%/50%, claims ≥30%/100% |
| Accuracy | Every determination supported by WebSearch evidence |
| Transparency | Audit trail fully documented |
| Efficiency | Batch existence checks first, then deep investigation on issues |
| No overstepping | Factual verification only, no quality judgments |
