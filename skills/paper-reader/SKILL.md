---
name: paper-reader
description: |
  Turns one or more academic papers into a single self-contained interactive HTML file the user can open directly in their browser. Use this skill whenever a user uploads research papers (PDF, text, or URL) and wants to study them, take quizzes, explore key concepts, or chat with an AI about the content. Trigger when the user says "help me read this paper", "analyze this paper", "create a reader for these papers", "extract this paper", or uploads any academic PDF. The skill reads all papers, extracts structured data, merges glossary terms across papers, and outputs one ready-to-use HTML file — no further steps needed from the user.
---

# Paper Reader Skill

Reads one or more academic papers and outputs a single self-contained HTML file. The user opens it in their browser and gets a fully interactive reading environment — library, critical analysis, quiz, glossary, Thematic Synthesis Lab, and AI chat — with all paper data already embedded.

## Trigger Conditions

### Trigger Keywords

**English:** read papers interactively, create a reader, paper reader, interactive study, study tool, HTML reader, analyze papers visually, explore papers, paper explorer, build a reader, interactive paper analysis

**中文:** 互動閱讀, 論文閱讀器, 建立閱讀工具, 互動學習, 論文瀏覽器, 視覺化論文分析

### Auto-Activation Conditions

This skill should activate automatically when:
1. **User has selected papers** (from paper-selector) and says "create a reader" or "make an interactive tool" or "I want to study these visually"
2. **User uploads PDFs** and asks for an interactive reading environment, study tool, or HTML output
3. **User wants quiz-based or glossary-based paper exploration** — e.g., "quiz me on these papers," "build a glossary across papers"
4. **After paper-selector completes** and the user wants an interactive study tool rather than deep reading

### Pipeline Context

This is an **optional parallel branch after paper-selector**, at the same level as paper-deep-reader. The user chooses one or both:

```
paper-skimmer → paper-selector ─┬→ paper-deep-reader → lit-review-generator
                                └→ paper-reader (interactive HTML study tool)
```

- **Reads from:** The "Selected" sheet in `{project}_papers.xlsx` (produced by paper-selector) to identify which papers to process
- **Requires:** Actual PDF files of the selected papers
- **Writes to:** `{project}_paper_reader.html` (a self-contained interactive HTML file)
- **Relationship to paper-deep-reader:** paper-reader produces a structured interactive study tool with quiz, glossary, and synthesis views. paper-deep-reader produces mentored analytical paragraph summaries for writing. They serve different purposes and can both be used on the same papers.

### Knowledge Base Integration

When operating within the Research Knowledge Base context (invoked via `/kb` or when a KB project is active):

1. **Auto-fill domain**: Instead of asking the user for their domain, read `layer1-researcher/` to determine the researcher's field. Use this to tailor `practicalImplications` extraction automatically.

2. **Layer 2 glossary enrichment**: After building the merged glossary (Step 3), consult `layer2-field/field-summary.md` to:
   - Enrich glossary definitions with field-specific context where Layer 2 has relevant concept nodes
   - Flag new concepts not yet in Layer 2 as potential additions
   - Ensure glossary terminology is consistent with the KB's established vocabulary

3. **Output location**: Save the HTML file to `Research Knowledge Base/projects/active/[project-name]/` instead of the default workspace.

4. **Writing utility**: The structured extraction (keyFindings, strengths, weaknesses, practicalImplications) can be consumed by writing skills. When a KB project is active, the extracted data supplements (but does not replace) paper-deep-reader's paragraph summaries for lit-review-generator and other writing skills.

When NOT in a KB context, the skill operates exactly as described below — all KB integration steps are skipped.

### Does NOT Trigger

| Scenario | Use Instead |
|----------|-------------|
| User wants a quick skim or catalog of papers | paper-skimmer |
| User wants to filter/score papers by relevance | paper-selector |
| User wants mentored deep reading with Bloom-taxonomy Q&A and analytical paragraph summaries | paper-deep-reader |
| User wants to write a literature review | lit-review-generator |
| User wants a formal peer review simulation of their own manuscript | peer-reviewer |
| User wants to search for papers to read | article-search |

---

## What this skill does

1. Reads all papers the user provides (PDF, text, or URL)
2. Extracts structured content for each paper across 4 dimensions
3. Merges glossary terms across papers (no duplicates), with `relatedPapers` populated for every shared concept
4. Embeds all data into the HTML template using the correct injection procedure
5. Outputs one complete `.html` file — double-click to open, everything is ready

---

## Step 1 — Read all papers

**CRITICAL: Template Check Before Starting**
Before doing anything else, locate the template file. Try these paths in order:
1. This skill's own `references/paper-reader-template.html` (relative to SKILL.md)
2. User uploads folder (if the user uploaded it manually)

If neither path exists, tell the user:
> "I can't find the Paper Reader template. Please upload `paper-reader-template.html` to the conversation and I'll assemble your reader."

**Wait for the template.** Do not proceed to read papers without it.

**Ask for Domain**
Ask the user what domain or field they are working in (default is AI-EdTech) so you can tailor the `practicalImplications` extraction to their specific context.

Read every paper the user has provided before extracting anything.

If the user uploads PDFs, extract text using pdfplumber or pypdf (install via `pip install pdfplumber --break-system-packages` if needed). If they paste text or provide URLs, use those directly.

**Read each paper fully before extracting. Do not skim.**

If multiple papers are provided, process them all before moving to Step 2.

---

## Step 2 — Extract structured content for each paper

For each paper, produce a JSON object matching **exactly** this schema. Do not omit or rename fields.

```json
{
  "id": "author-year",
  "title": "Full paper title",
  "authors": "Last, F., Last, F., & Last, F.",
  "year": 2024,
  "journal": "Journal or Conference Name",
  "elevatorPitch": "50 words or fewer: what problem this paper solves and how.",
  "abstract": "The paper's actual abstract, verbatim or closely paraphrased.",
  "methodology": "1–3 sentence description of the research design, sample, instruments, and analytical approach.",
  "keyFindings": [
    "Finding 1 — specific, not vague",
    "Finding 2",
    "Finding 3"
  ],
  "futureWork": [
    "Limitation or open question the authors themselves acknowledge",
    "Future direction 2"
  ],
  "strengths": [
    "Methodological or conceptual strength 1",
    "Strength 2",
    "Strength 3"
  ],
  "weaknesses": [
    "External critique not acknowledged by the authors",
    "Weakness 2",
    "Weakness 3"
  ],
  "keyQuotes": [
    "Most memorable sentence from the paper, verbatim."
  ],
  "pedagogicalImplications": [
    "Practical implication for teaching or learning 1",
    "Implication 2"
  ],
  "keyConcepts": [
    "Concept Name 1",
    "Concept Name 2"
  ],
  "practicalImplications": [
    "What this paper means for practitioners in the target domain (default: AI-EdTech) — specific, actionable, not generic.",
    "Implication 2"
  ],
  "quiz": [
    {
      "question": "A specific comprehension or critical-thinking question",
      "options": [
        "Option A — plausible but wrong",
        "Option B — correct answer",
        "Option C — plausible but wrong",
        "Option D — plausible but wrong"
      ],
      "correctAnswer": 1,
      "explanation": "Why the correct answer is right, citing this paper's content."
    }
  ]
}
```

Note: `glossaryTerms` is built separately in Step 3 — do not include it per-paper.

---

## Step 3 — Build the merged glossary

Collect all `keyConcepts` across every paper. For each unique concept, create one glossary entry. If the same concept appears in multiple papers, list all paper IDs in `relatedPapers` — never duplicate an entry.

**`relatedPapers` is critical — do not treat it as optional.** It is the primary data source for the Thematic Synthesis Lab. If `relatedPapers` is missing or incomplete, the synthesis view will be empty. For every concept that appears in more than one paper, you must list all relevant paper IDs. When in doubt, be inclusive rather than sparse.

```json
[
  {
    "term": "Self-Regulated Learning",
    "definition": "One-sentence plain-language definition.",
    "explanation": "2–3 paragraph in-depth explanation of the concept, its origins, and how it appears across the loaded papers.",
    "example": "A concrete real-world example of this concept in action.",
    "relatedPapers": ["darvishi-2024", "huang-2023"]
  }
]
```

---

## Step 3.5 — Build the paper network (multi-paper only)

**Skip this step if fewer than 2 papers are loaded.**

Analyse relationships across all papers and produce a `paperNetwork` object. This powers the **Paper Network** view in the HTML, which renders as two layers: (1) an auto-generated SVG relationship diagram at the top showing paper nodes and labeled directed edges, and (2) detail cards below each edge. Claude only needs to supply the correct JSON data — the SVG diagram is built entirely by the template's JavaScript and requires no additional work from Claude.

Read all papers again holistically before generating edges. Do not generate edges from memory of individual extractions — look for actual argumentative, methodological, and conceptual connections.

```json
{
  "sharedQuestions": [
    {
      "question": "One sentence describing a research question that 2+ papers address",
      "papers": ["author-year", "author-year"]
    }
  ],
  "methodologicalClusters": [
    {
      "approach": "e.g. 'Randomized Controlled Trial', 'Ethnographic Field Study', 'Systematic Review'",
      "papers": ["author-year"]
    }
  ],
  "edges": [
    {
      "from": "author-year",
      "to": "author-year",
      "type": "provides_foundation | empirically_tests | contradicts | extends | replicates | challenges_assumption | methodologically_complements",
      "evidence": "explicit_citation | textual_inference | thematic_overlap",
      "evidenceQuote": "Verbatim sentence from either paper that supports this edge, or null if none",
      "confidence": "high | medium | low",
      "description": "1–2 sentences explaining what this relationship means concretely"
    }
  ],
  "divergencePoints": [
    {
      "topic": "Name of the contested claim or construct",
      "positions": [
        { "paper": "author-year", "stance": "This paper's position in 1 sentence" }
      ]
    }
  ]
}
```

**Edge type definitions:**
- `provides_foundation` — Paper A's theory, framework, or construct is adopted as a basis by Paper B
- `empirically_tests` — Paper B provides empirical data that tests a claim made in Paper A
- `contradicts` — Paper B's findings directly oppose Paper A's on the same variable or outcome (require genuine directional conflict, not merely different results in different populations)
- `extends` — Paper B builds on Paper A's scope, population, or context without contradicting it
- `replicates` — Paper B attempts to reproduce Paper A's study design or findings
- `challenges_assumption` — Paper B questions a methodological or theoretical assumption Paper A relies on, without necessarily contradicting its findings
- `methodologically_complements` — Papers address the same question with different methods (e.g. lab vs. field, quantitative vs. qualitative) at different ecological validity levels

**Confidence rules:**
- `high` — Supported by explicit cross-citation AND direction of argument is unambiguous
- `medium` — No cross-citation but the textual evidence is clear and the inference is defensible
- `low` — Inferred from thematic overlap only; no direct textual support

**Critical constraints:**
- Never generate `contradicts` edges for papers that merely have different findings in different contexts — contradiction requires the same construct measured in comparable conditions with opposing directional results
- Never generate `provides_foundation` without being able to name the specific theory or framework being adopted
- Keep `evidenceQuote` under 50 words; null is better than a fabricated quote
- Aim for 2–6 edges total for a 3-paper set; do not force edges where none exist
- `divergencePoints` should only appear when there is a genuine interpretive or empirical disagreement, not merely different research foci

---





Find the data injection block in the template:

```html
<script id="paper-data" type="application/json">
{"papers":[],"glossaryTerms":[]}
</script>
<script>init();</script>
```

Replace **only the contents of the paper-data script tag** with the assembled data:

```json
{
  "papers": [ /* all extracted paper objects from Step 2 */ ],
  "glossaryTerms": [ /* merged glossary from Step 3 */ ],
  "paperNetwork": { /* network object from Step 3.5, or null if single paper */ }
}
```

**Critical — do not move or remove the `<script>init();</script>` line that follows the data block.** This call must appear after the `paper-data` closing tag so the DOM element exists when `init()` runs. If `init()` is placed inside or before the data block, the app will load with an empty library.

**CRITICAL: Validation Before Output**
Before calling `create_file`, you MUST validate the JSON data:
1. **JSON Validity:** Ensure the JSON is structurally sound and parses correctly.
2. **Data Completeness:** Verify that both `papers` and `glossaryTerms` arrays exist.
3. **Paper Count Match:** Count the items in the `papers` array. It MUST exactly match the number of papers you read in Step 1. If it does not, fix the extraction before proceeding.
4. **Essential Fields:** Check that every paper has an `id`, `title`, and `practicalImplications` array.

If any validation fails, do not create the HTML file silently. Fix the data or alert the user.
Output the complete HTML to the workspace outputs folder (or KB project folder if in KB context), then use `present_files` to deliver it.

Say:
> **Your Paper Reader is ready.** Open `paper-reader.html` in any browser — all papers are pre-loaded. To use AI chat, enter your Anthropic API key in the Research Assistant tab.

---

## Quality standards

**elevatorPitch**: Active sentence: "This paper [does X] by [method Y], finding [Z]." Hard limit: 50 words. Not a shortened abstract.

**methodology**: For original research, name the design, sample, instruments, and analysis method. For review articles, book chapters, or opinion pieces, describe the corpus being synthesised and the synthesis approach — e.g. "Narrative review synthesising 5 empirical studies spanning museum visits, large-scale assessment, classroom surveys, case study, and online workshop analysis. No original data collection." Never force a single-study methodology description onto a paper that does not have one.

**keyFindings**: Complete, citable claims. Include statistics or effect sizes where reported. No findings generic enough to apply to any paper. For review articles, findings are the conclusions the authors draw from their synthesis — not summaries of individual studies reviewed.

**futureWork**: Authors' own acknowledged limitations and next steps only. Strictly distinct from `weaknesses`.

**strengths / weaknesses**: Critical assessments, not summaries. Weaknesses should name what the limitation prevents us from concluding — not just "small sample size." For review articles, weaknesses include selection bias in study choice, lack of systematic search criteria, and overgeneralisation across heterogeneous samples.

**keyQuotes**: 1–2 sentences that crystallise the paper's argument or coin a concept. Hard limit: maximum 40 words or 2-3 lines. No methodological boilerplate.

**glossaryTerms explanation**: Substantial enough to stand alone as a mini explainer. Not a restatement of the definition.

**practicalImplications**: 2–3 implications specifically for practitioners in the user's dom