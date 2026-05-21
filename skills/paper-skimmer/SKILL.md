---
name: paper-skimmer
description: "Quick-scan academic papers and extract structured information into a per-project Excel spreadsheet, integrated with the Research Knowledge Base. Use this skill whenever the user wants to skim, scan, extract key info from, or catalog a research paper — whether uploaded as a PDF, pasted as text, or referenced by content in the conversation. Also trigger when the user mentions adding a paper to their literature spreadsheet, building a reading log, or organizing papers for a project. Handles both single papers and batches. The output is always an .xlsx file with one row per paper, maintained per named project. When a Knowledge Base project is active, outputs go to the project folder and Layer 1 literature selection rules guide the skimming."
---

# Paper Skimmer

Quickly extract structured information from empirical research papers and organize it into a per-project Excel spreadsheet. Integrates with the Research Knowledge Base when a project context is available.

---

## Trigger Conditions

### Trigger Keywords

**English:** skim paper, skim this, scan paper, extract paper info, catalog paper, quick read, quick scan, add to spreadsheet, add to my project, add paper, paper extraction, reading log, organize papers, paper summary, summarize this paper, what does this paper say, log this paper, process these papers, batch skim, skim these PDFs, extract from paper, paper to spreadsheet, build literature spreadsheet, paper database, collect papers

**中文:** 略讀論文, 快速掃描, 提取論文資訊, 加入專案, 論文整理, 建立文獻表, 論文目錄, 掃描這篇, 加到試算表, 論文摘錄

### Auto-Activation Conditions

This skill should activate automatically when:
1. **User uploads a PDF** and says anything like "skim," "scan," "extract," "what's this about," "add this to my project," or "summarize"
2. **User pastes academic text** (identifiable by abstract, methodology, references sections) and asks for extraction or summary
3. **User mentions a project name** with a paper — e.g., "add this to my teacher-retention project"
4. **User has multiple PDFs** and wants to process them — e.g., "I have 10 papers to go through"
5. **User asks to build or update a literature spreadsheet** for any project

### Pipeline Context

This is the **first skill** in the academic pipeline. Its output (`{project}_papers.xlsx`) feeds into:
- **paper-selector** (for filtering by relevance)
- **paper-deep-reader** (for in-depth analysis of selected papers)
- **lit-review-generator** (as supporting context for the review)

### Knowledge Base Integration

When operating within the Research Knowledge Base context (invoked via `/kb` or when a KB project is active):

1. **Output location**: Save the spreadsheet to the active project folder: `Research Knowledge Base/projects/active/[project-name]/skimmed-papers.xlsx` instead of the default workspace location. Use the project name from the KB, not a separate project name prompt.

2. **Layer 1 guidance**: Before skimming, check if `Research Knowledge Base/layer1-researcher/rules/literature-selection.md` exists. If it does, read it and use these rules to guide what you prioritize and highlight during extraction. For example, if the researcher prefers mechanistic explanations, pay extra attention to papers' theoretical framing and causal claims.

3. **Progress summary**: After processing a batch of papers, update `Research Knowledge Base/projects/active/[project-name]/progress-summary.md` with a synthesis of the broad research landscape observed across all skimmed papers — key themes, dominant methodologies, apparent gaps, and emerging patterns. This summary helps the researcher understand the state of the field before diving deeper.

4. **Papers reference**: After processing, also update `Research Knowledge Base/projects/active/[project-name]/papers-reference.md` with a reference list entry for each skimmed paper (Author, Year, Title).

When NOT in a KB context, the skill operates exactly as described below — all KB integration steps are skipped.

---

### Does NOT Trigger

| Scenario | Use Instead |
|----------|-------------|
| User wants to select/filter papers from an existing spreadsheet | paper-selector |
| User wants a thorough, in-depth reading with critical analysis | paper-deep-reader |
| User wants to write a literature review from collected papers | lit-review-generator |
| User wants an interactive HTML reader for studying papers | paper-reader |

---

## When This Skill Activates

A user wants to skim or catalog one or more academic papers. They may:
- Upload a PDF and say "skim this" or "add this to my project spreadsheet"
- Paste paper text and ask for extraction
- Ask to process multiple papers for a project
- Reference a project name and want to append new papers to an existing spreadsheet

## Core Workflow

```
Step 1: Project Name → Step 2: Read Paper → Step 3: Extract Fields → Step 3.5: User Confirms → Step 4: Write .xlsx → Step 5: Next Steps
                              ↓ (on failure)
                         Error Handling table
```

### Step 1: Identify the Project Name

Ask the user which project this paper belongs to, unless they've already named one. The project name determines the spreadsheet filename: `{project-name}_papers.xlsx`. Use kebab-case or snake_case for the filename.

If the user has previously mentioned a project name in this conversation, reuse it without asking again.

### Step 2: Read the Paper

Determine the input type and acquire text:

| Input type | How to acquire text | On failure |
|------------|-------------------|------------|
| **PDF upload** | Use the Read tool or bash (pdfplumber/pypdf) to extract text | If empty/garbled/exception → see Error Handling. Do not proceed with empty text. |
| **Pasted text** | Work directly with the text in the conversation | N/A |
| **URL / DOI** | Not supported by this skill. Ask user to upload the PDF or paste the abstract. | Inform user and wait. |

**Reading strategy — READ these sections, in this order:**

| Priority | Section | What to extract | Time budget |
|----------|---------|----------------|-------------|
| 1 | **Title** | Core topic, variables, design signal | Glance |
| 2 | **Abstract** | RQ, method mention, key findings — often sufficient alone | 30 sec |
| 3 | **Introduction** (end only) | "The Current Study" / "The Present Study" subsection if present → study purpose, rationale, how it extends prior work. If no such subsection, read the last 2-3 paragraphs for RQs/hypotheses. | 1-2 min |
| 4 | **Conclusion / Discussion** (last 1-2 paragraphs) | Main takeaway, practical implications, acknowledged limitations | 30 sec |

**SKIP these sections entirely** — their content is not needed for the skimming spreadsheet and is reserved for paper-deep-reader:

| Skip | Reason |
|------|--------|
| Methods / Methodology | Abstract's method mention is sufficient (e.g., "RCT with 200 participants") |
| Results / Findings | Abstract's findings summary + discussion interpretation is sufficient |
| References / Appendices | Not relevant to extraction |

### Step 3: Extract Information

For each paper, extract these fields:

| Field | What to Capture | Guidance |
|-------|----------------|----------|
| **Author(s)** | Last names of all authors (e.g., "Smith, Jones, & Lee") | Use APA-style author listing |
| **Year** | Publication year | Integer |
| **Title** | Full paper title | Preserve original casing |
| **Research Question / Purpose** | The main RQ or study purpose in one sentence | Paraphrase concisely; if multiple RQs, capture the primary one. Look in the "Current Study" subsection first, then abstract, then end of introduction. |
| **Method Summary** | Study design and sample only — from the abstract | Keep to 1 brief sentence (e.g., "RCT with 200 teachers" or "Qualitative case study, 12 interviews"). Extract this from the abstract only — do NOT read the Methods section. |
| **Key Findings** | The 2-3 most important conclusions | Brief phrases joined by semicolons. Derive from the abstract and conclusion — do NOT read the Results section for detailed statistics. Focus on what was concluded, not the numbers. |

If a field genuinely cannot be determined from the available text, write "Not identified" rather than guessing.

**Example of a completed extraction:**

| Field | Value |
|-------|-------|
| Authors | Garcia, M., Berger, T., & Tanaka, Y. |
| Year | 2022 |
| Title | Effect of Elaborated Feedback on Self-Regulated Learning in Undergraduate Education |
| RQ / Purpose | Whether elaborated feedback with metacognitive prompts improves self-regulated learning compared to standard corrective feedback |
| Method Summary | RCT with 284 undergraduate psychology students over 8 weeks |
| Key Findings | Elaborated feedback significantly improved metacognitive self-regulation and academic performance; no effect on time management or effort regulation |

Note the level of detail: RQ is one sentence, method is one sentence from the abstract, findings are 2-3 key conclusions without detailed statistics. This is the target — concise enough to scan across 20+ rows in a spreadsheet.

### Step 3.5: Confirm Extraction with User

**Before writing to the spreadsheet, present the extracted data to the user for confirmation:**

> **Extracted from [Paper Title]:**
>
> | Field | Value |
> |-------|-------|
> | Authors | [extracted] |
> | Year | [extracted] |
> | Title | [extracted] |
> | RQ / Purpose | [extracted] |
> | Method | [extracted] |
> | Key Findings | [extracted] |
>
> **Does this look correct? Should I add it to your `{project}_papers.xlsx`?**

Wait for user confirmation before running the script. If the user corrects any field, use their correction.

**When processing a large batch (5+ papers):** After confirming the first 1-2 papers individually, ask: "Want me to continue showing each extraction, or should I process the rest and show a summary at the end?" If they choose the summary route, process all remaining papers and present a single summary table for review before writing.

### Step 4: Write to the Excel Spreadsheet

Use the helper script at `scripts/append_paper.py` (located in this skill's directory) to either create a new spreadsheet or append to an existing one.

Run it via bash:

```bash
python "<skill-directory>/scripts/append_paper.py" \
  --file "<output-path>/{project_name}_papers.xlsx" \
  --authors "Smith, Jones, & Lee" \
  --year 2023 \
  --title "Paper Title Here" \
  --rq "What is the effect of X on Y?" \
  --method "Quasi-experimental design with 150 participants; pre-post surveys analyzed with ANCOVA" \
  --findings "X significantly improved Y (p < .01); No effect found for Z; Moderating role of W confirmed"
```

The script handles:
- Creating a new workbook with formatted headers if the file doesn't exist
- Appending a new row if the file already exists
- Professional formatting (header styling, column widths, text wrapping)
- Duplicate detection (warns if a paper with the same title already exists)

**After running the script:** Check the exit code. If the script fails, follow the Error Handling procedures below. If successful, confirm to the user what was added and how many papers are now in the spreadsheet.

### Step 5: Offer Next Steps

After processing, briefly let the user know the paper was added and offer:
- "Want me to skim another paper for this project?"
- If they have multiple papers, offer to process them in sequence.

## Processing Multiple Papers

If the user provides several papers at once (multiple PDFs or a batch of text):

**Sequencing:**
1. Confirm the project name and total paper count with the user
2. Process papers one at a time, in the order provided
3. For each paper: Read → Extract → Confirm (Step 3.5) → Write (Step 4)
4. Track progress: after each paper, briefly note "[N] of [Total] done"
5. After all papers: present a batch summary table showing all added papers

**Adaptive confirmation (per Step 3.5):** Confirm individually for the first 1-2 papers. Then ask: "Want me to continue showing each extraction, or process the rest and show a summary?" Respect the user's choice for the remainder of the batch.

**Batch failure handling:** If a paper fails mid-batch (corrupt PDF, unreadable text), log the failure, inform the user, and **continue with the remaining papers**. Do not abort the entire batch. After the batch, report:
> "Processed [X] of [Y] papers successfully. [Z] failed:
> - [Paper filename]: [reason — e.g., 'image-only PDF, no extractable text']
>
> Would you like to retry the failed ones with a different format (e.g., paste the abstract manually)?"

Give a brief summary after all papers are processed (e.g., "Added 4 papers to your project spreadsheet. It now has 12 entries total.").

## Edge Cases

- **Non-empirical papers** (theoretical, conceptual, review papers): Still extract what you can. For Method Summary, write the paper type (e.g., "Theoretical analysis" or "Systematic literature review of 45 studies"). For Key Findings, capture the main arguments or conclusions.
- **Non-English papers with English abstracts**: Extract from the English abstract. Note the original language in the findings field if relevant.
- **Incomplete papers** (e.g., only abstract available): Extract what's available and note which fields are incomplete.
- **Very short papers / extended abstracts** (< 3 pages): Likely conference abstracts or short reports. Extract what's available. For Method Summary, it's acceptable to write "Conference abstract — limited method detail."

## Error Handling

| Scenario | Detection | Action |
|----------|-----------|--------|
| **Corrupt or unreadable PDF** | pdfplumber/pypdf raises exception or returns garbled text | Inform user: "This PDF appears to be corrupted or unreadable. Could you provide a text version or a different file?" Skip the paper; do not write a blank row. |
| **Image-only PDF (scanned)** | Extracted text is empty or near-empty (< 50 characters) despite multiple pages | Inform user: "This PDF appears to be scanned images without selectable text. Please provide a text-based PDF or paste the abstract manually." |
| **Script failure** (`append_paper.py` errors) | Non-zero exit code or stderr output | Show the error to the user. **Fallback:** present the extraction as a formatted table in chat so no data is lost, then offer: (a) retry the script, (b) create a new spreadsheet with `_v2` suffix, or (c) skip the spreadsheet and continue with the next paper. |
| **Spreadsheet locked or corrupted** | Script cannot open or write to the existing .xlsx file | Inform user: "The spreadsheet appears to be locked or corrupted." **Fallback:** create a new spreadsheet with `_v2` suffix and note the issue. Offer to merge the two files later. |
| **Duplicate paper detected** | Script warns that a paper with the same title already exists | Present the duplicate to the user: "A paper titled '[title]' already exists in the spreadsheet. (a) Skip — don't add it again, (b) Add anyway — may be a different edition or version, (c) Update the existing row with this new extraction." Wait for user choice. |
| **Missing critical fields** | Title or Authors cannot be identified from the text | Write "Not identified" for that field. Flag in chat: "I couldn't identify [field] from this paper — you may want to fill it in manually after reviewing the spreadsheet." Never guess or fabricate. |
| **PDF extraction produces partial text** | Text extracted but clearly truncated (e.g., cuts off mid-sentence, missing sections) | Inform user: "I was only able to extract partial text from this PDF (the text cuts off after [section]). I'll extract what I can, but some fields may be incomplete." Proceed with extraction, marking incomplete fields. |

## Important Notes

- The spreadsheet is the deliverable. Always save it to the user's workspace folder.
- Keep extractions concise — this is a quick-scan tool, not a deep analysis tool. Each field should be brief enough to scan in a table view.
- Preserve the user's project organization. One spreadsheet per project, always append.
- **No silent failures.** If anything goes wrong — script error, unreadable PDF, write failure — always inform the user immediately. Never skip a paper or write a blank row without explanation.
