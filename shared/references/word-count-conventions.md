# Word Count Conventions

> **Origin:** Adapted from academic-research-skills `shared/references/word_count_conventions.md`  
> **Consumers:** paper-writer (abstract, full paper), grant-writer (page/word limits), any skill formatting output for a venue

## The Canonical Algorithm: Whitespace-Split

All writing-pipeline skills count words as:

```python
len(body.split())
```

Split on any whitespace run, count the resulting non-empty tokens.

### Why This Algorithm

1. **Reproducible.** Same UTF-8 text → same number every time.
2. **Matches Microsoft Word default.** Most authors check word count in Word, which uses a whitespace-equivalent algorithm.
3. **Conservative under hyphenation.** "State-of-the-art" counts as 1 token (not 4). This systematically reports a lower total — the safer direction when chasing a hard cap.

### What It Counts

| Token | Count |
|---|---|
| `state-of-the-art` | 1 |
| `2020-2024` | 1 |
| `Smith, John-Paul` | 2 |
| `e.g.,` | 1 |
| `(n=42)` | 1 |

Whitespace runs collapse to one delimiter. Markdown formatting (`**bold**`, `*italic*`) is part of the surrounding token.

---

## The 3–5% Buffer Rule

Reserve **3–5% below the stated hard cap** as buffer.

For a 250-word abstract: 3% buffer → target 242 words; 5% buffer → target 237 words.

### Why

1. **Algorithm divergence absorption.** Even if the publisher's tool counts ~3% higher, the abstract still meets the cap.
2. **Editor trimming room.** Reviewers occasionally request phrase changes that add 2–3 words.
3. **Title/header absorption.** Some publishers count running titles against the abstract cap.

### When to Use 3% vs 5%

- **3%** when protected hedges (see `protected-hedging-phrases.md`) consume ≥10% of word budget. Tighter buffer keeps room for substance.
- **5%** when the publisher's algorithm is unstated or hedges are minimal.

---

## Non-Space-Delimited Languages (CJK)

Mandarin, Japanese, Korean, Thai, and Lao do not delimit words with whitespace. The canonical algorithm produces meaningless totals on these texts.

For these languages:
1. Use **character count**, not word count. Most publishers specify character caps (e.g., Mandarin abstract often capped at 300 or 500 characters).
2. Apply **1–2% buffer** at the character level.
3. Track which unit (words vs characters) applies to each section.

For **mixed-language** text (e.g., Mandarin with English technical terms), count each segment in its native unit and report both numbers.

---

## Practical Guidance for Writing Skills

- **Before drafting:** confirm the venue's word/character limit and counting convention with the user.
- **During drafting:** track running word count against target (cap minus buffer).
- **After drafting:** verify final count with `len(body.split())` and report to the user.
- **If publisher uses stricter counting** (e.g., hyphenated-as-N): compute both totals and use the stricter one.
- **If cap is ambiguous:** default to whitespace-split plus 5% buffer.
