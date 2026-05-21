# Skill Routing Guide

Maps user intents to the correct skill. Use this when it's unclear which skill should handle a request.

---

## Quick Reference

| User wants to... | Skill | Module |
|-------------------|-------|--------|
| Set up a new Knowledge Base | **kb-init** | kb-core |
| Manage KB (add concepts, link papers, update) | **kb** | kb-core |
| Check KB health, archive projects, update Layer 1/2 | **kb-health** | kb-core |
| Consolidate KB, prune dormant nodes | **kb-dream** | kb-core |
| Search for papers on a topic | **article-search** | paper-pipeline |
| Quickly screen paper abstracts for relevance | **paper-skimmer** | paper-pipeline |
| Select which papers to read in depth | **paper-selector** | paper-pipeline |
| Read a paper with visual HTML output | **paper-reader** | paper-pipeline |
| Deep-read a paper with Bloom-taxonomy mentoring | **paper-deep-reader** | paper-pipeline |
| Write a full research paper (all sections) | **paper-writer** | writing-pipeline |
| Write only the Introduction | **intro-writer** | writing-pipeline |
| Write only the Literature Review section | **lit-review-generator** | writing-pipeline |
| Write only the Methods section | **method-writer** | writing-pipeline |
| Write only the Discussion section | **discussion-writer** | writing-pipeline |
| Write a grant proposal | **grant-writer** | writing-pipeline |
| Get peer review feedback on a manuscript | **peer-reviewer** (full/quick/methodology-focus) | writing-pipeline |
| Get peer review feedback on a grant proposal | **peer-reviewer** (grant-review mode) | writing-pipeline |
| Verify revisions address prior review comments | **peer-reviewer** (re-review mode) | writing-pipeline |

---

## Disambiguation: "Literature Review"

Users say "literature review" meaning at least 4 different things:

| What they actually want | How to tell | Route to |
|------------------------|-------------|----------|
| **Find papers** on a topic | "search for," "find papers about," "what's out there on" | **article-search** |
| **Screen and select** papers for a project | "which of these should I read," "help me pick" | **paper-skimmer** → **paper-selector** |
| **Write the lit review section** of a paper | "write my literature review," "draft the lit review," has a KB project with papers already collected | **lit-review-generator** |
| **Comprehensive research survey** (standalone document) | "systematic review," "comprehensive overview," "survey the field" | **article-search** → **lit-review-generator** (standalone mode) |

**Decision rule:** If the user has papers already and wants prose → lit-review-generator. If they need to find papers first → article-search (then lit-review-generator after).

---

## Disambiguation: "Review"

| What they actually want | Route to |
|------------------------|----------|
| **Review my paper** (get feedback) | **peer-reviewer** |
| **Review my grant** (get feedback) | **peer-reviewer** (grant-review mode) |
| **Review this paper I'm reading** (understand it) | **paper-deep-reader** |
| **Review my revisions** (verify changes) | **peer-reviewer** (re-review mode) |

---

## Disambiguation: "Write my paper"

| What they actually want | Route to |
|------------------------|----------|
| Full paper, all sections | **paper-writer** (orchestrates section writers) |
| Just one section | The specific section writer (intro/methods/discussion/lit-review) |
| Grant proposal | **grant-writer** |
| Research report (not for journal) | **paper-writer** with adjusted output format |

---

## Pipeline Flows

### Paper Pipeline (reading)
```
article-search → paper-skimmer → paper-selector → paper-deep-reader
                                                 → paper-reader (parallel branch)
```

### Writing Pipeline (writing a paper)
```
paper-writer orchestrates:
  intro-writer → lit-review-generator → method-writer → [results] → discussion-writer
  → abstract → integrity check → peer-reviewer → revise → re-review → final
```

### Grant Pipeline
```
grant-writer (11 phases, self-contained)
  → optionally delegates Phase 10 to peer-reviewer (grant-review mode)
```

### KB Lifecycle
```
kb-init → kb (ongoing management) → kb-health (maintenance) → kb-dream (consolidation)
```

---

## Cross-Module Handoffs

| From | To | When |
|------|----|------|
| article-search | paper-skimmer | Papers found, need screening |
| paper-selector | paper-deep-reader | Papers selected, need reading |
| paper-selector | paper-reader | Papers selected, need visual reading |
| paper-deep-reader | kb | Claims extracted, need KB integration |
| paper-writer | intro-writer | Stage 2 |
| paper-writer | lit-review-generator | Stage 3 |
| paper-writer | method-writer | Stage 4 |
| paper-writer | discussion-writer | Stage 6 |
| paper-writer | peer-reviewer | Stage 9, 11 |
| grant-writer | peer-reviewer | Phase 10 (optional) |
| peer-reviewer | paper-writer | Review complete, revision needed |

---

## Mode Spectrum: Fidelity vs Ori