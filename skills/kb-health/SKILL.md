---
name: kb-health
description: "Knowledge base health check, maintenance, and diagnostics. Validates structural integrity, checks for orphaned references, stale data, paper network consistency, and cross-layer inconsistencies. Also handles project archiving (with Layer 2 promotion and Layer 1 reflection), Layer 1 on-demand updates, and Layer 2 on-demand expansion. Use when: 'check my kb', 'kb health', 'archive project', 'update my researcher profile', 'update Layer 1', 'add concept to Layer 2', 'expand Layer 2', 'kb maintenance', 'consistency check', 'fix my kb'."
metadata:
  version: "2.0.0"
  created: "2026-04-19"
  updated: "2026-04-23"
  depends_on: ""
  status: active
---

# KB Health & Maintenance Skill

This skill handles maintenance, diagnostics, and structural updates for the Research Knowledge Base. It is separate from initialization (`/kb-init`) and daily project operations (`/kb`).

## Knowledge Base Location

All knowledge base files live under the user's workspace folder at: `Research Knowledge Base/`

**Path resolution at runtime:** Use the workspace mount path provided by the environment and append `Research Knowledge Base/`. Never hardcode a session-specific path.

## Shared Resources

Scripts and reference files are in the main kb-skill directory:
- Scripts: `system/kb-skill/scripts/`
- References: `system/kb-skill/references/`

Install PyYAML before using scripts: `pip install pyyaml --break-system-packages`

## Does NOT Trigger

| Scenario | Use Instead |
|----------|-------------|
| KB doesn't exist yet or Layer 1/2 not initialized | `/kb-init` |
| User wants to create a project, manage claims, or do daily work | `/kb` |
| User wants memory consolidation (vitality scoring, dormant node pruning) | `/kb-dream` |

## Operations

### 1. Health Check / Diagnostics

Run a comprehensive check on the KB and report issues.

#### Structure Check
Verify all expected directories and files exist:
- `kb-state.yaml`, `system/kb-config.yaml`
- `layer1-researcher/narrative-profile.md` and `rules/` with 6 expected files: `writing-style.md`, `reasoning-style.md`, `theoretical-orientation.md`, `methodological-preferences.md`, `interpretation-patterns.md`, `literature-selection.md`
- `layer2-field/graph.yaml`, `relationship-schema.yaml`, `concepts/`, `methods/`
- `projects/active/`, `projects/archived/`

#### Consistency Check
1. **Orphaned cross-references**: Scan claims for `method_ref` pointing to non-existent MET-XXX in Layer 2 graph. Scan arguments for `claim_id` pointing to non-existent CLM-XXX in the same project. Scan arguments for `concept_id` pointing to non-existent CON-XXX in Layer 2 graph.

2. **Stale paper references**: Check that `source_id` (PAP-XXX) in claims matches entries in the project's `papers-reference.md`.

3. **Paper network integrity** (for projects with `paper-network.yaml`):
   - All node IDs in `paper-network.yaml` must match entries in `papers-reference.md`
   - All edge `source` and `target` must reference valid node IDs
   - All `shared_claims` entries must reference valid CLM-XXX IDs in `claims.yaml`
   - Node `claim_count` should match actual claim count for that paper's `source_id`
   - Flag approved edges whose `shared_claims` reference claims that have since been rejected or removed

4. **Missing hints**: Scan for cross-references without `_hint` fields (claim_hint, concept_hint, method_hint, target_hint) and report them.

5. **Missing tags**: Scan claims, arguments, and concepts for entries without `tags` lists.

6. **Graph integrity**: Validate all relationships in `graph.yaml` against `relationship-schema.yaml`. Check that relationship targets exist as nodes.

7. **Isolated nodes**: Flag any nodes in `graph.yaml` with zero relationships (neither source nor target in any relationship). Every node must have at least one connection. Report isolated nodes as **Warning** items and recommend adding appropriate relationships using the relationship schema.

8. **Field intelligence integrity**: Check that all field intelligence entries in `graph.yaml` (types: gap, open_question, theoretical_constraint, methodological_limitation, research_guide) have required fields:
   - All types: `id`, `type`, `name`, `statement`, `tags`, `sources`
   - gap: `significance`
   - open_question: `current_state`
   - theoretical_constraint: `implications`
   - methodological_limitation: `impact`, `workarounds`
   - research_guide: `guide_type` (must be `theoretical` or `practical`)

9. **Field summary sync**: Compare `layer2-field/field-summary.md` against `graph.yaml` to ensure:
   - Concept and method counts match
   - Every field intelligence entry in graph.yaml has a corresponding one-line summary in field-summary.md
   - No entries in field-summary.md reference IDs that don't exist in graph.yaml
   - If out of sync, offer to regenerate field-summary.md

10. **State manifest staleness**: Compare `kb-state.yaml` last_updated to current state by re-running:
   ```bash
   python "system/kb-skill/scripts/update_state.py" --kb-root <kb-path>
   ```

#### Report Format
Present findings as:
- **OK**: things that look good
- **Warning**: non-critical issues (missing hints, missing tags, stale network counts)
- **Error**: broken references, missing required files, orphaned network edges

Offer to fix warnings automatically (add missing hints by looking up IDs, add empty tag lists, update stale network node counts).

**Example report:**
> **KB Health Report**
> - OK: Folder structure complete (14 directories, 8 core files)
> - OK: Graph integrity — 23 concepts, 8 methods, 47 relationships, all valid
> - Warning: 3 claims missing `method_hint` fields (CLM-012, CLM-018, CLM-031)
> - Warning: 2 isolated nodes in graph (CON-019, MET-007)
> - Error: PAP-005 referenced in claims but not found in papers-reference.md
> - Error: field-summary.md lists 24 concepts but graph.yaml has 23
>
> **Auto-fixable:** 3 missing hints, 1 field-summary sync. Fix these now?

**If the health check itself fails** (e.g., `graph.yaml` is unparseable, `kb-state.yaml` is corrupted): Report which file is broken and stop the check at that point. Offer: (a) back up the broken file and recreate it from available data, or (b) abort and let the user fix manually. Never silently skip a corrupted file.

### 2. Archive a Project

Read `system/kb-skill/references/project-lifecycle.md` for the full archive workflow.

**Summary** — 5 steps:
1. **Confirm** with the user
2. **Check & Move**: Use `archive_project.py --action check` then `--action move`
3. **Create Layer 2 Project Node**: Use `archive_project.py --action summarize`, improve the auto-summary, present for approval, add to graph via `yaml_manager.py`
4. **Propose Layer 2 Promotions**: Use `archive_project.py --action promotions`, present candidates, apply approved ones
5. **Layer 2 Field Intelligence Feedback**: Review the project's findings for generalizable field intelligence updates:
   - **New gaps discovered** during project work → propose new GAP entries
   - **Gaps addressed** (partially or fully) by this project → update existing GAP entry statements
   - **Constraints confirmed/refuted** by project findings → update TC entry implications
   - **New limitations encountered** in hands-on method use → propose new ML entries or update existing ones
   - **New open questions** raised by the project → propose new OQ entries
   - **Concept refinements** from deep engagement → propose edits to concept nodes
   - Present all proposals grouped by type, apply after user approval
   - **Regenerate `field-summary.md`** after any Layer 2 updates
6. **Layer 1 Reflection**: Read `system/kb-skill/references/layer1-operations.md` Post-Project Reflection section. Review override log, project trajectory, propose Layer 1 updates.

```bash
# Archive scripts
python "system/kb-skill/scripts/archive_project.py" --kb-root <kb-path> --project <name> --action <check|move|summarize|promotions>

# Add project node to graph
python "system/kb-skill/scripts/yaml_manager.py" --kb-root <kb-path> --action add-node --entry '<JSON>'

# Update state after archiving
python "system/kb-skill/scripts/update_state.py" --kb-root <kb-path>
```

**Archive checkpoints:**
- After step 1 (confirm): User must explicitly approve archiving. Show project name and file count.
- After step 3 (Layer 2 project node): Present the auto-summary for approval before adding to graph.
- After step 4 (promotions): Present all promotion candidates; apply only approved ones.
- After step 5 (field intelligence): Present proposals grouped by type; apply only approved ones.
- After step 6 (Layer 1 reflection): Present proposed Layer 1 updates; apply only approved ones.

**Script error handling for all operations:**

| Scenario | Action |
|----------|--------|
| Script not found | Stop. Report missing script path. |
| `archive_project.py --action check` fails | Report error. Do not proceed to `--action move`. |
| `archive_project.py --action move` fails | Report error. Project stays in `active/`. No data loss. |
| `yaml_manager.py` fails on a single entry | Log failure, skip entry, continue with remaining. Report at end. |
| `update_state.py` fails | Warn: "State file may be stale. Run `/kb-health` to refresh." |
| Any script raises ImportError | Auto-install missing package, retry once. |

### 3. Layer 1 — On-Demand Update

Read `system/kb-skill/references/layer1-operations.md` for details.

**From new thinking**: When the user wants to update their researcher model:
1. Listen to what they want to add or change
2. Determine which component it affects (narrative profile or which of the 6 rule categories)
3. Read the current content of that file
4. Propose specific edits with tracked reasoning — show a before/after diff
5. Apply after user approval. Log the change in `override-log.yaml` with date and rationale

**From a new publication**: When the user has a new publication to add:
1. Place the file in `layer1-researcher/my-publications/`
2. Detect format: if `Name.md` exists (same base name as PDF) → read markdown (preferred, token-efficient); otherwise → read PDF directly. Load `Name_meta.json` for citation info if available. Broken image links in markdown are expected — use caption text and skip missing files.
3. Add a registry entry in `my-publications.yaml` with `extraction_status: pending`
4. Read the paper and extract evidence of writing style, reasoning patterns, theoretical stances, methodological preferences, and interpretation habits (see layer1-operations.md "Extracting from Publications")
5. Compare with existing Layer 1 content — identify confirmations, additions, and tensions
6. Pay special attention to what's **new or different** compared to earlier work
7. Propose targeted updates to profile and rules, citing specific sections
8. Apply after approval, update registry to `extraction_status: extracted`

### 4. Layer 2 — On-Demand Expansion

Read `system/kb-skill/references/layer2-operations.md` for details.

**Manual additions**:
- **Add a concept**: Gather name, definition, boundaries, examples, **and at least one relationship** → add to graph with `yaml_manager.py` → create markdown if complex → regenerate `field-summary.md`
- **Add a method**: Gather details using the method template → add to graph **with at least one relationship** (e.g., `is_measured_by` from a concept) → create markdown file → regenerate `field-summary.md`
- **Add field intelligence** (gap, open question, constraint, limitation, research guide): Gather required fields per type (see `layer2-operations.md` "Add Field Intelligence") → **add at least one typed relationship** (pertains_to, asks_about, constrains, limits, or addresses) → add to `graph.yaml` → regenerate `field-summary.md`
- **Add relationships**: Identify source/target, validate type against schema, add via `yaml_manager.py`
- **Edit existing**: Read current content, propose edits, apply after approval → regenerate `field-summary.md` if field intelligence or coverage changed
- **Register new relationship type**: Add to `relationship-schema.yaml` after validation

**From a new fundamental reading**: When the user has a new foundational text to add:
1. Place the file in `layer2-field/fundamental-readings/`
2. Detect format: if `Name.md` exists (same base name as PDF) → read markdown (preferred, token-efficient); otherwise → read PDF directly. Load `Name_meta.json` for citation info if available. Broken image links in markdown are expected — use caption text and skip missing files.
3. Add a registry entry in `fundamental-readings.yaml` with `extraction_status: pending`
4. Read the paper and compare with the existing graph — identify what's new vs. already covered
5. Extract: new concepts → propose nodes **with relationships**; refinements to existing concepts → propose edits; new methods → propose nodes **with relationships**; new relationships → propose with validation; **new field intelligence** (gaps, open questions, constraints, limitations, guides) → propose entries **with typed relationships**; challenges to existing knowledge → flag. **No isolated nodes** — every new node must connect to at least one existing node.
6. Present all proposals grouped by type (concepts, methods, relationships, field intelligence, challenges)
7. Apply approved changes, update registry entry with `nodes_added`, `relationships_added`
8. **Regenerate `field-summary.md`** to reflect new content

```bash
# Graph operations
python "system/kb-skill/scripts/graph_ops.py" --kb-root <kb-path> --action <search|browse|relations|path|summary|neighbors> [options]

# Add/edit nodes and relationships
python "system/kb-skill/scripts/yaml_manager.py" --kb-root <kb-path> --action <add-node|add-rel> [options]
```

### 5. Refresh State Manifest

Run at the end of any maintenance operation:
```bash
python "system/kb-skill/scripts/update_state.py" --kb-root <kb-path>
```

## Edge Cases

- **KB not initialized yet:** If `kb-state.yaml` shows L1 or L2 not initialized, redirect to `/kb-init` instead of running health checks on incomplete data.
- **Empty graph.yaml (0 nodes):** Health check should report this as an Error, not attempt consistency checks on an empty graph.
- **Project has no claims:** Archiving step 4 (promotions) has nothing to promote. Skip it with a note.
- **User wants to un-archive:** Not supported by this skill. Inform user they can manually move the folder from `archived/` back to `active/`.
- **Multiple operations requested at once** (e.g., "archive project X and add a new concept"): Process sequentially. Complete one operation fully (including state refresh) before starting the next.
