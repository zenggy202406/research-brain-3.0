# Research Brain 3.0

A KB-centric research skill set for [Claude](https://claude.ai) that turns academic reading, knowledge management, and scholarly writing into a unified, evidence-grounded workflow. Built as a Claude plugin with 16 skills across 3 modules.

## What It Does

Research Brain 3.0 manages the full lifecycle of academic research — from discovering papers to writing grant proposals — all organized around a persistent **Research Knowledge Base** (KB) that accumulates and connects your knowledge across projects.

### The Three Modules

**Paper Pipeline** — Find, screen, and deeply read academic papers.

- `article-search` — Search Google Scholar with a 4-stage keyword generator (exploratory → topical → evidential → citation-targeted). Integrates with [Google-Scholar-MCP-Server](https://github.com/JackKuo666/Google-Scholar-MCP-Server) for live search.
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
|-------|------|----------|-------------|
| **Layer 1** | Researcher Model | Your methodological preferences, writing style profile, publication list, field expertise | Across all projects |
| **Layer 2** | Field Knowledge Graph | Concepts, methods, theories, gaps, and open questions in your field | Across all projects |
| **Layer 3** | Project Knowledge | Research questions, claims, arguments, paper references, competing explanations | Per project |

All writing skills follow a strict **grounding policy**: Layer 3 is primary evidence, Layer 2 provides field context, Layer 1 informs style and preferences, and external knowledge is minimized and flagged.

## Shared Resources

The `shared/` directory contains protocols that all writing skills enforce:

| Resource | Purpose |
|----------|---------|
| `evidence-integrity-rules.md` | 8 rules: no fabrication, evidence-first writing, transparent speculation, gap-tag vocabulary, confidence calibration |
| `writing-quality-check.md` | AI-typical term detection, punctuation control, structure patterns, burstiness targets |
| `style-calibration-protocol.md` | 6-dimension author voice profiling stored in Layer 1 |
| `integrity-verification.md` | Citation hallucination detection (5 types), two verification modes (30% sampling and 100%) |
| `ground-truth-isolation.md` | Reviewer rubrics never leak into writer context — prevents reward hacking |
| `references/protected-hedging-phrases.md` | Epistemic hedges are budget-protected during abstract compression |
| `references/word-count-conventions.md` | Canonical word-counting algorithm with 3-5% buffer rule |
| `references/irb-terminology-glossary.md` | Anonymity vs confidentiality vs de-identification vs pseudonymization |
| `references/psychometric-terminology-glossary.md` | True reverse-coding vs contrast items, acquiescence and recall bias mitigation |

## Installation

### As a Claude Plugin

1. Download the latest `research-brain-3.0.plugin` from [Releases](https://github.com/zenggy202406/research-brain-3.0/releases).
2. In Claude Desktop, go to **Settings → Plugins → Install from file**.
3. Select the `.plugin` file.

### From Source

Clone the repo and point Claude to it:

```bash
git clone https://github.com/zenggy202406/research-brain-3.0.git
```

### Required: Google Scholar MCP

The `article-search` skill requires the Google Scholar MCP server for live paper search. Install it separately:

1. Install [Google-Scholar-MCP-Server](https://github.com/JackKuo666/Google-Scholar-MCP-Server) following its README.
2. Configure the MCP server in Claude with your environment.

Without this MCP, the paper pipeline works but `article-search` cannot perform live Google Scholar queries.

## Getting Started

### 1. Initialize Your Knowledge Base

> "Initialize my knowledge base"

This runs `kb-init`, which creates the 3-layer directory structure and walks you through setting up your researcher profile.

### 2. Search for Papers

> "Search for papers on [your topic]"

This triggers `article-search`, which generates search keywords, queries Google Scholar, and presents results for your confirmation.

### 3. Read and Process Papers

> "Skim these papers" → "Select the best ones" → "Deep read this paper"

The paper pipeline screens, selects, and extracts knowledge from papers into your KB.

### 4. Write

> "Write my introduction" | "Write my grant proposal" | "Write my full paper"

Writing skills pull evidence from your KB. Every claim traces to a source. Unsupported ideas are flagged with `[MATERIAL GAP]` or `[WEAK EVIDENCE]` tags.

### 5. Review

> "Review my paper" | "Review my grant proposal"

The peer-reviewer simulates 7 independent reviewers and produces an editorial decision with a revision roadmap.

## Routing Guide

See [`docs/routing-guide.md`](docs/routing-guide.md) for the full skill routing table, disambiguation guides ("literature review" can mean 4 different things), pipeline flow diagrams, and a mode spectrum classifying each skill on the fidelity-originality axis.

## Project Structure

```
research-brain-3.0/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest
├── skills/                      # All 16 skills (flat)
│   ├── article-search/          # Paper pipeline
│   ├── paper-skimmer/
│   ├── paper-selector/
│   ├── paper-reader/
│   ├── paper-deep-reader/
│   ├── kb-init/                 # KB core
│   ├── kb/
│   ├── kb-health/
│   ├── kb-dream/
│   ├── intro-writer/            # Writing pipeline
│   ├── lit-review-generator/
│   ├── method-writer/
│   ├── discussion-writer/
│   ├── paper-writer/
│   ├── grant-writer/
│   └── peer-reviewer/
├── shared/                      # Shared protocols and references
│   ├── evidence-integrity-rules.md
│   ├── writing-quality-check.md
│   ├── style-calibration-protocol.md
│   ├── integrity-verification.md
│   ├── ground-truth-isolation.md
│   ├── references/
│   │   ├── protected-hedging-phrases.md
│   │   ├── word-count-conventions.md
│   │   ├── irb-terminology-glossary.md
│   │   └── psychometric-terminology-glossary.md
│   └── templates/
│       ├── style-profile.yaml
│       ├── writing-state.yaml
│       └── integrity-log.yaml
├── docs/
│   └── routing-guide.md
├── LICENSE
└── README.md
```

## Design Principles

**Evidence-first writing.** Every empirical claim traces to a KB source or is explicitly flagged as speculative. No claim is presented as established fact without evidence.

**No fabrication.** Paper titles, author names, statistics, DOIs, and quotes are never invented. If uncertain, the skill says so and asks.

**Human-in-the-loop.** Every phase pauses for user confirmation. No stage proceeds without explicit approval. The user drives — the skills assist.

**KB-grounded.** Layer 3 project knowledge is the primary source. Layer 2 field knowledge provides context. External knowledge is minimal and flagged.

**Transparent uncertainty.** Speculative points use calibrated language ("We speculate that..." not "Research shows that..."). A speculation log tracks density. Gap tags (`[MATERIAL GAP]`, `[WEAK EVIDENCE]`, `[GAP]`) mark evidence gaps visibly.

## Version History

| Version | Description |
|---------|-------------|
| **3.0** | KB-centric rewrite. 16 skills across 3 modules. New: method-writer, paper-writer orchestrator, grant-writer, peer-reviewer. Absorbed writing quality, style calibration, and integrity verification from academic-research-skills. Added ground-truth isolation, protected hedging, IRB/psychometric glossaries, gap-tag vocabulary, mode spectrum. |
| **2.0** | Previous version at [research-brain-v2.0](https://github.com/zenggy202406/research-brain-v2.0). Module-based architecture with paper-pipeline, kb-writing, and academic-pipeline reference. |

## Acknowledgements & Credits

This project builds on and is grateful to:

### [academic-research-skills](https://github.com/Imbad0202/academic-research-skills) by Imbad0202

The academic-pipeline module (deep-research, academic-paper, academic-paper-reviewer) served as the reference architecture for several components in Research Brain 3.0. Specifically absorbed and adapted:

- **Writing Quality Check** — AI-typical term detection, punctuation control, and burstiness targets (adapted into `shared/writing-quality-check.md`)
- **Style Calibration Protocol** — 6-dimension author voice profiling (adapted into `shared/style-calibration-protocol.md`)
- **Integrity Verification** — 5-type citation hallucination taxonomy and two-mode verification (adapted into `shared/integrity-verification.md`)
- **Peer Reviewer Architecture** — 7-agent review simulation with independent review iron rules (adapted into `skills/peer-reviewer/`)
- **Protected Hedging Phrases** — Budget-protected epistemic hedges for abstract compression (adapted into `shared/references/protected-hedging-phrases.md`)
- **Word Count Conventions** — Canonical counting algorithm and buffer rule (adapted into `shared/references/word-count-conventions.md`)
- **IRB Terminology Glossary** — Anonymity/confidentiality/de-identification/pseudonymization distinctions (adapted into `shared/references/irb-terminology-glossary.md`)
- **Psychometric Terminology Glossary** — Reverse-coding vs contrast items, bias mitigation (adapted into `shared/references/psychometric-terminology-glossary.md`)
- **Ground-Truth Isolation Pattern** — Reviewer-writer context separation (adapted into `shared/ground-truth-isolation.md`)

The original academic-pipeline is retained as a read-only reference in `_reference/` (excluded from the plugin distribution).

### [Google-Scholar-MCP-Server](https://github.com/JackKuo666/Google-Scholar-MCP-Server) by JackKuo666

Provides the Google Scholar search capability used by the `article-search` skill via MCP tools (`search_google_scholar_key_words`, `search_google_scholar_advanced`, `get_author_info`).

### [Claude](https://claude.ai) by [Anthropic](https://anthropic.com)

Research Brain 3.0 is built as a plugin for Claude's Cowork mode and Claude Code, using the Claude Plugin SDK architecture.

## License

[MIT](LICENSE)

Copyright (c) 2026 zenggy202406
