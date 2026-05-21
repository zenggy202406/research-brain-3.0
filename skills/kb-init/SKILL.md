---
name: kb-init
description: "First-time initialization of the Research Knowledge Base. Handles Layer 1 Researcher Model setup (structured interview + extraction from user's own publications), Layer 2 Field Knowledge Base seeding (from fundamental readings), and folder structure verification. Supports both raw PDF and preprocessed markdown input. Use when: initialize kb, set up knowledge base, seed Layer 2, initialize Layer 1, researcher profile setup, add my publications, add fundamental readings."
metadata:
  version: "2.1.0"
  created: "2026-04-19"
  updated: "2026-04-23"
  depends_on: "xlsx"
  status: active
---

# KB Initialization Skill

This skill handles first-time setup of the Research Knowledge Base. It is separate from daily operations (`/kb`) and maintenance (`/kb-health`).

## Knowledge Base Location

All knowledge base files live under the user's workspace folder at: `Research Knowledge Base/`

**Path resolution at runtime:** The absolute path depends on the session. Use the workspace mount path provided by the environment (e.g., the folder the user selected) and append `Research Knowledge Base/`. Never hardcode a session-specific path — it changes every session.

## Shared Resources

Scripts and reference files are in the main kb-skill directory:
- Scripts: `system/kb-skill/scripts/`
- References: `system/kb-skill/references/`

Install PyYAML before using scripts: `pip install pyyaml --break-system-packages`

## When to Trigger

Check `kb-state.yaml` first. This skill is needed when:
- `layer1.initialized` is `false` → Run Layer 1 setup
- `layer2.total_nodes` is `0` → Run Layer 2 seeding
- The KB folder structure is missing or incomplete → Run folder verification

If both Layer 1 and Layer 2 are initialized, redirect the user to `/kb` for daily operations or `/kb-health` for updates.

## Reading Format Detection

Publications and fundamental readings can be stored as raw PDFs or preprocessed markdown. **Preprocessed markdown is preferred** (3-5x cheaper in tokens).

**Format A — Raw PDF** (fallback):
```
folder/AuthorLastName_Year_ShortTitle.pdf
```

**Format B — Preprocessed markdown** (preferred):
```
folder/
  AuthorLastName_Year_ShortTitle.pdf          # original (may be kept or removed)
  AuthorLastName_Year_ShortTitle.md           # full text as markdown
  AuthorLastName_Year_ShortTitle_meta.json    # structured metadata (title, authors, year, journal, etc.)
  fig1.png                                    # extracted figures (same folder)
```

**How to detect**: If `folder/Name.md` exists (same base name as PDF) → use Format B (read .md, load `_meta.json` for citation info). Otherwise → use Format A (read PDF directly).

**Broken image links**: The user may delete irrelevant figure files. When an in-text image link fails (file not found), use the caption text and skip the missing file.

## Workflow Overview

```
Step 1: Verify Folder Structure
         ↓
Step 2: Initialize Layer 1 (Researcher Model)
   Source A: Extract from publications → Checkpoint A (review patterns)
   Source B: Structured interview (validate + refine) → Checkpoint B (confirm model)
   → Write narrative-profile.md + 6 rules/*.md files
         ↓
Step 3: Seed Layer 2 (Field Knowledge Base)
   Read fundamental readings → Extract graph entries → Checkpoint C (approve graph)
   → Write graph.yaml + concept/method detail files
         ↓
Step 4: Post-Initialization
   Generate field-summary.md → Update kb-state.yaml → Checkpoint D (final summary)
```

## Operations

### 1. Verify KB Folder Structure

Before any initialization, ensure the KB has the expected structure:

```
Research Knowledge Base/
├── kb-state.yaml
├── system/
│   ├── kb-config.yaml
│   └── kb-skill/ (shared scripts + references)
├── layer1-researcher/
│   ├── narrative-profile.md
│   ├── override-log.yaml
│   ├── my-publications.yaml
│   ├── my-publications/
│   └── rules/
├── layer2-field/
│   ├── field-summary.md          # compact ~40-line briefing — READ FIRST for Layer 2 context
│   ├── graph.yaml                # full knowledge graph (concepts, methods, field intelligence)
│   ├── relationship-schema.yaml
│   ├── fundamental-readings.yaml
│   ├── fundamental-readings/
│   ├── index.md
│   ├── concepts/
│   └── methods/
└── projects/
    ├── active/
    └── archived/
```

Create any missing directories or files. After verification, confirm to the user: "KB folder structure verified — [N] directories created/confirmed."

**If `kb-state.yaml` is missing or unparseable:** Create a fresh one with all flags set to `false` / `0`. Warn the user: "No existing state file found — starting from a clean slate."

### 2. Initialize Layer 1 — Researcher Model

Read `system/kb-skill/references/layer1-operations.md` for the full protocol. If the file is missing or unreadable, stop and inform the user: "Cannot find layer1-operations.md — the KB system files may be incomplete. Please verify the `system/kb-skill/references/` folder."

Layer 1 initialization uses **two complementary sources**:

#### Source A: The User's Own Publications
The researcher's publications are the strongest evidence for their researcher model. If the user has publications available:

1. Ask the user to provide their publications (placed in `layer1-researcher/my-publications/`)
2. Detect format for each publication (see Reading Format Detection above)
3. Register each in `my-publications.yaml` with `extraction_status: pending`:
   ```yaml
   - id: "pub_001"
     file: "Smith_2021_SelfRegulation.pdf"
     format: "pdf"          # or "markdown" if .md exists
     extraction_status: pending  # → extracted | failed
     year: 2021
   ```
4. Process chronologically (oldest first) to capture evolution
5. For each publication, extract evidence of:
   - **Writing style**: prose patterns, argument structure, hedging, citation integration
   - **Reasoning style**: argument construction, handling of competing explanations, causal language
   - **Theoretical orientation**: frameworks invoked, level of explanation preferred
   - **Methodological preferences**: designs chosen, statistical approaches, limitations framed
   - **Interpretation patterns**: how findings are discussed, null results handled, generalization degree

6. After processing all publications, synthesize patterns and note any evolution over time

**Checkpoint A:** After publication extraction (before interview), present the extracted patterns to the user for review: "I've analyzed [N] publications. Here are the patterns I found: [summary]. Shall I proceed to the interview to validate and refine these?"

**If a PDF fails to parse** (empty text, garbled output, exception): Log it, inform the user ("Could not extract text from [filename] — skipping"), mark it as `extraction_status: failed` in `my-publications.yaml`, and continue with the remaining publications. Do not abort the batch.

#### Source B: Structured Interview
Conduct the 3-part interview (see layer1-operations.md):
1. **Narrative Profile** — informed by publication analysis if available → write `narrative-profile.md`
2. **Categorized Rules** — for the following 6 categories, establish rules grounded in both self-report and publication evidence → write one file per category under `rules/`:
   - `writing-style.md` — prose voice, hedging, structure preferences
   - `reasoning-style.md` — argument construction, causal language, competing explanations
   - `theoretical-orientation.md` — preferred frameworks, level of explanation
   - `methodological-preferences.md` — designs, statistical approaches, sample expectations
   - `interpretation-patterns.md` — findings discussion, null results, generalization
   - `literature-selection.md` — what makes a paper worth reading, inclusion/exclusion heuristics
3. **Cross-Category Review** — check consistency across the 6 rule files; flag contradictions (e.g., "prefers qualitative" in methodology but "values large samples" in interpretation)

When publications are available, the interview becomes a **validation and refinement** step rather than the sole source. Present extracted patterns and ask the user to confirm, adjust, or add nuance.

**Checkpoint B:** After the full Layer 1 interview, present the complete researcher model (narrative profile + categorized rules) and ask: "Does this researcher model look accurate? I'll write it to the KB once you confirm."

### 3. Seed Layer 2 — Field Knowledge Base

Read `system/kb-skill/references/layer2-operations.md`, specifically the "Fundamental Readings" section. If the file is missing or unreadable, stop and inform the user — same as Layer 1.

Layer 2 seeding uses **fundamental readings** — canonical texts in the user's research field:

1. Ask the user to provide foundational texts (review papers, textbook chapters, major theoretical works)
2. Place files in `layer2-field/fundamental-readings/`
3. Detect format for each reading (see Reading Format Detection above)
4. Register each in `fundamental-readings.yaml` with type and domain tags:
   ```yaml
   - id: "fr_001"
     file: "Bronfenbrenner_1979_EcologyHumanDev.md"
     format: "markdown"
     type: "theoretical"    # theoretical | review | empirical-landmark
     domain: ["ecological systems theory", "human development"]
     processing_status: pending  # → processed | failed
   ```
5. Process in order: broad reviews → theoretical papers → landmark empirical papers
6. For each reading, extract concepts, methods, relationships, and **field intelligence** (gaps, open questions, theoretical constraints, methodological limitations, research guides)
7. Claude also proposes additional core concepts and field intelligence entries the field KB should include
8. Compile and present the full proposed graph for review
9. Apply approved items using `yaml_manager.py`
10. Create markdown detail files for complex concepts and all methods
11. Update each reading's registry entry

**Checkpoint C:** After compiling the proposed graph (step 8), present the full list of concepts, methods, relationships, and field intelligence entries. Wait for user approval before writing anything to `graph.yaml`. The user may remove, rename, or add entries.

```bash
# Add nodes to graph
python "system/kb-skill/scripts/yaml_manager.py" --kb-root <kb-path> --action add-node --entry '<JSON>'

# Add relationships
python "system/kb-skill/scripts/yaml_manager.py" --kb-root <kb-path> --action add-rel --source-id <id> --rel-type <type> --target-id <id>

# Update state after seeding
python "system/kb-skill/scripts/update_state.py" --kb-root <kb-path>
```

**Script error handling:**

| Scenario | Detection | Action |
|----------|-----------|--------|
| `yaml_manager.py` not found | FileNotFoundError or non-zero exit | Stop. Inform user: "Script not found at [path]. Check `system/kb-skill/scripts/` exists." |
| `yaml_manager.py` fails mid-batch | Non-zero exit on one node/rel | Log which entry failed (show stderr). Skip it, continue with remaining entries. Report failures at the end. |
| `update_state.py` fails | Non-zero exit | Warn user: "State file update failed — KB data is written but `kb-state.yaml` may be stale. You can re-run `/kb-health` to fix." |
| PyYAML not installed | ImportError in stderr | Run `pip install pyyaml --break-system-packages` automatically, then retry once. |
| `graph.yaml` locked or corrupted | Write error or YAML parse error | Stop. Inform user. Offer: (a) back up and recreate `graph.yaml`, or (b) abort and troubleshoot manually. |

### 4. Post-Initialization

After both Layer 1 and Layer 2 are initialized:
1. Generate `layer2-field/field-summary.md` — the compact ~40-line briefing with concept/method counts and one-line entries for each field intelligence item (see layer2-operations.md "Regenerate field-summary.md")
2. Run `update_state.py` to refresh `kb-state.yaml`
3. Inform the user that the KB is ready
4. Suggest next steps:
   - Create their first project using `/kb`
   - Add more publications or readings over time using `/kb-health`

**Checkpoint D (final):** Present a summary: "KB initialization complete. Layer 1: [N] publications processed, [M] rules established. Layer 2: [X] concepts, [Y] methods, [Z] field intelligence entries seeded from [K] fundamental readings. Ready for `/kb`."

## Resuming Interrupted Initialization

If the user returns after a partial initialization (session ended mid-process), check `kb-state.yaml`:

- **L1 false, L2 = 0 nodes:** Full init needed — start from Step 2.
- **L1 true, L2 = 0 nodes:** Skip Layer 1, start from Step 3.
- **L1 false, L2 > 0 nodes:** Unusual. Ask user: "Layer 2 exists but Layer 1 isn't set up. Initialize Layer 1 now?"
- **Both done but `extraction_status: pending` entries exist:** Offer to resume unfinished extraction.

Always confirm detected state with the user before continuing.

## Edge Cases

- **No publications available:** Skip Source A. Interview-only Layer 1. Note in profile that model needs refinement when publications arrive.
- **User wants Layer 2 only:** Confirm L1 is initialized via `kb-state.yaml`, then skip to Step 3.
- **User wants Layer 1 only:** Run Steps 1-2 only. Layer 2 can be seeded later.
- **Non-academic publications** (blogs, reports): Extract patterns but weight lower. Note `type: informal` in registry.
- **10+ publications:** Batch in groups of 3-5. Present interim patterns after each batch; ask whether to continue.
- **Non-English readings:** Process if text available. Note language in registry. Use original terminology + English translations.
