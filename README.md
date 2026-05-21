# Research Brain 3.0

A KB-centric research skill set for [Claude](https://claude.ai) that turns academic reading, knowledge management, and scholarly writing into a unified, evidence-grounded workflow. Built as a Claude plugin with 16 skills across 3 modules.

## What It Does

Research Brain 3.0 manages the full lifecycle of academic research — from discovering papers to writing grant proposals — all organized around a persistent **Research Knowledge Base** (KB) that accumulates and connects your knowledge across projects.

### The Three Modules

**Paper Pipeline** — Find, screen, and deeply read academic papers.

- `article-search` — Search Google Scholar with a 4-stage keyword generator (exploratory → topical → evidential → citation-targeted). Integrates with [google-scholar-mcp](https://github.com/fatwang2/search-google-scholar) for live search.
- `paper-skimmer` — Screen batches of paper abstracts for relevance using structured criteria.
- `paper-selector` — Evaluate screened papers and select which to read in depth.
- `paper-reader` — Read papers with a visual HTML output for structured extraction.
- `paper-deep-reader` — Mentored deep reading with Bloom-taxonomy questioning, claim extraction, and KB integration.

**KB Core** — Create and maintain a 3-layer Research Knowledge Base.

- `kb-init` — Initialize a new KB with the 3-layer structure.
- `kb` — Day-to-day KB operations: add concepts, link papers, manage claims and arguments.
- `kb-health` — Health checks, project archiving, Layer 1/2 on-demand updates, consistency diagnostics.
- `kb-dream` — Memory consolidation inspired by sleep: prune dormant nodes, detect near-duplicates, propose missing relationships.

**Writing Pipeline** — Write papers and grant proposals grounded in KB evidence.

- `intro-writer` — Draft Introduction sections with structured literature framing.
- `lit-review-generator` — Draft Literature Review sections or standalone reviews with thematic synthesis.
- `method-writer` — Draft Methods sections with IRB-aware consent language and psychometric instrument guidance.
- `discussion-writer` — Draft Discussion sections connecting findings to prior work and theory.
- `paper-writer` — Orchestrate full paper writing through a 13-stage pipeline (plan → draft all sections → integrity check → peer review → revise → finalize).
- `grant-writer` — Interactive grant proposal writer with agency-specific templates (MOST/NSTC, NSF, NIH, EU Horizon).
- `peer-reviewer` — Simulate multi-perspective peer review with 7 agents and 7 modes, including grant-review mode.

## Knowledge Base Architecture

The KB uses a 3-layer model:

| Layer | Name | Contains | Persistence |
|-------|-