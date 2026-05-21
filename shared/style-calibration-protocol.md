# Style Calibration Protocol

> **Origin:** Adapted from academic-research-skills `shared/style_calibration_protocol.md`  
> **Adapted for:** KB-grounded writing pipeline  
> **Consumers:** All writing-pipeline skills; stored in `layer1-researcher/writing-calibration/`

## Purpose

Learns the author's natural writing voice from past writing samples and applies it as a soft guide during paper drafting. The goal is **personalization** — the author's voice should come through in the final text, within the boundaries of discipline conventions.

> **Design boundary**: This is NOT a humanizer. We do not aim to evade AI detectors. We aim to produce text that sounds like the author wrote it, because the author's judgment and style are part of scholarly identity.

---

## KB Integration

### Storage
The Style Profile is stored as `layer1-researcher/writing-calibration/style-profile.yaml` in the Research Knowledge Base. Once calibrated, it persists across all projects and writing sessions.

### When to Calibrate
- **First time**: During `kb-init` or on first use of any writing skill, if no style profile exists
- **Update**: When the user provides new writing samples or requests recalibration
- **Auto-update proposal**: After `kb-dream` detects enough new authored papers in the KB to warrant recalibration (suggests, does not auto-execute)

### Relationship to Writing Quality Check
The style profile feeds into `writing-quality-check.md`:
- Terms flagged as AI-typical may be exempt if they appear in the author's natural vocabulary
- Burstiness targets are overridden by the author's measured patterns
- Conflicts are logged, not silently resolved

---

## Calibration Flow

### Step 1: Sample Collection

Ask the user:
> "Do you have past papers or writing samples you'd like me to learn your style from? Providing 3+ samples helps me match your natural voice. This is optional."

**Requirements**:
- Minimum 3 samples recommended (1-2 produce unreliable profiles)
- Samples should be the user's own writing (not co-authored sections they didn't write)
- Same language as the target paper preferred
- Same discipline preferred but not required

**Acceptable formats**: PDF, DOCX, Markdown, plain text, pasted excerpts

### Step 2: Dimension Extraction

Analyze each sample across 6 dimensions:

#### Dimension 1: Sentence Length Distribution
- Mean word count per sentence
- Standard deviation (captures variability)
- Rhythm pattern: alternating short-long, or steady length?
- Example: `{mean: 22, stddev: 8, rhythm: "variable — mixes 8-word punchy sentences with 35-word complex ones"}`

#### Dimension 2: Paragraph Length Distribution
- Mean sentences per paragraph
- Variation across sections
- Example: `{mean_sentences: 5, variation: "moderate — 3-7 sentences, shorter in Methods"}`

#### Dimension 3: Vocabulary Preferences
- **Hedging patterns**: "suggests" vs "indicates" vs "implies"
- **Transition words**: "However" vs "Nevertheless" vs "Yet"
- **Preferred verbs**: reporting verbs for citations ("found" vs "demonstrated" vs "showed")
- **Formality level**: conversational academic to highly formal
- Example: `{hedging: ["suggests", "appears to", "may"], transitions: ["However", "In contrast", "Yet"], reporting: ["found", "argued", "noted"], formality: "moderate-formal"}`

#### Dimension 4: Citation Integration Style
- Narrative ratio: "Smith (2024) found..." vs "(Smith, 2024)"
- Citation density: average citations per paragraph
- Citation placement: beginning (context-setting) vs end (evidence-backing)
- Example: `{narrative_ratio: 0.4, density: 2.3, placement: "mixed"}`

#### Dimension 5: Modifier Style
- Minimal vs elaborate: many adjectives/adverbs, or lean?
- Abstract vs concrete: preference for abstract concepts or concrete examples?
- Example: `{modifier_density: "minimal", abstraction: "concrete"}`

#### Dimension 6: Register Shifts
- How does tone change across paper sections?
- Example: `{shifts: "noticeable — cautious in Methods, increasingly assertive in Discussion"}`

### Step 3: Profile Synthesis

Combine the 6 dimensions into a Style Profile YAML file.

Report to the user:
> "I've analyzed your writing style from [N] samples. Key traits:
> - [1-sentence summary of most distinctive trait]
> - [1-sentence summary of second distinctive trait]
> I'll use this as a soft guide — discipline conventions always take priority."

Save to `layer1-researcher/writing-calibration/style-profile.yaml`.

---

## Consumption Rules — Priority System

```
Priority 1 (HARD): Discipline conventions
  → Cannot be violated. E.g., if the discipline requires third-person,
    the author's preference for first-person is overridden.

Priority 2 (STRONG): Target journal/venue conventions
  → If specified, its style norms take precedence.

Priority 3 (SOFT): Author's personal style
  → Applied only where it does not conflict with Priority 1 or 2.
```

### Conflict Resolution

When personal style conflicts with discipline or journal norms:
1. **Use the norm** (Priority 1 or 2 wins)
2. **Log the conflict** in draft metadata
3. **Notify the user** (once per draft, not per instance)

### Safe Dimensions (always applicable)
- Preferred transition words (within academic register)
- Hedging word choices
- Reporting verb preferences
- Citation integration ratio
- Modifier density (as long as precision is maintained)
- Sentence length variability patterns

### Risky Dimensions (check before applying)
- Voice (active vs passive) — discipline-dependent
- Paragraph length — journal-dependent
- Person (first vs third) — discipline-dependent
- Formality level — journal-dependent

---

## Edge Cases

### Insufficient Samples
If user provides < 3 samples: generate a partial profile with a warning.

### Mismatched Language
If samples are in a different language: extract transferable dimensions only (paragraph structure, citation style, modifier density). Skip vocabulary preferences.

### Co-authored Samples
Ask which sections they wrote. Analyze only those sections.

### Style Evolution
If samples span many years: weight recent samples more heavily (2x weight for samples within 2 years).
