# project-module-docs

A Claude Code skill that generates maintainable, feature-module documentation for any repository — built for both AI coding agents and human maintainers.

## What It Does

Analyzes a codebase and produces a structured documentation set organized by **feature modules** (not just folders), including:

- **Parent overview** — module tree, architecture diagram, cross-module relationships, reading order
- **Child module docs** — detailed implementation logic, source-code links, config/state tables, error/retry behavior, AI coding tips, and maintenance risks
- **Business flow diagrams** — Draw.io `.drawio` + exported PNG for every module and submodule

## Default Output Structure

```
docs/feature-modules/
├── README.md
├── diagrams/
│   ├── architecture.drawio
│   ├── architecture.drawio.png
│   ├── 01-*.drawio
│   └── 01-*.drawio.png
└── modules/
    ├── 01-*.md
    ├── 02-*.md
    ├── 03-large-module/
    │   ├── README.md
    │   ├── 01-*.md
    │   └── 02-*.md
    └── ...
```

## How It Works

Uses a **top-down, bottom-up, then reconcile** strategy:

1. **Top-down pass** — build a lightweight module map from entrypoints, routes, packages, domain terms, and data stores
2. **Bottom-up deep dives** — investigate each module independently from source evidence (delegated to subagents for repos with 4+ modules)
3. **Reconciliation pass** — update the parent tree, cross-module links, and diagrams using facts discovered in child modules

### Recursive Splitting

Oversized modules are recursively split into submodule docs when they exceed ~10 important files, mix multiple lifecycles (API / worker / persistence / integration), or would produce a flow diagram with 12+ nodes. The parent becomes a module index; each submodule gets the full child-doc treatment.

## Usage

Invoke the skill in Claude Code:

```
/project-module-docs
```

Or ask naturally:

> "Analyze this repo and generate feature-module documentation."

The skill auto-detects the repository language and writes docs in the user's language (Chinese for Chinese requests).

## Key Design Decisions

| Decision | Rationale |
| --- | --- |
| Feature modules, not directory modules | User-visible capabilities are more stable than folder layout |
| Source links as first-class deliverables | Every claim must be traceable to code |
| Draw.io with PNG export | Editable diagrams + instant visual preview |
| Subagent delegation for 4+ modules | Keeps main context small and evidence-oriented |
| Coverage reconciliation before writing | Prevents gaps and overlaps across child docs |
| Implementation detail standard | Child docs explain *how* behavior happens, not just *what* classes exist |

## Files

| Path | Purpose |
| --- | --- |
| `SKILL.md` | Skill definition — goal, workflow, validation rules |
| `agents/openai.yaml` | Agent interface config for skill invocation |
| `references/doc-structure.md` | Reusable skeletons for parent/child docs, delegation plans, coverage templates, and diagram checklists |

## Requirements

- [Draw.io desktop CLI](https://github.com/jgraph/drawio-desktop) (for PNG/SVG export of diagrams)
- [drawio-skill](https://github.com/Agents365-ai/drawio-skill.git) (Claude Code skill for generating Draw.io diagrams)

## License

MIT
