---
name: project-module-docs
description: Generate maintainable codebase feature-module documentation for repositories. Use when the user asks to analyze a project/repo and produce a parent module tree, feature module inventory, detailed child module implementation design docs, source-code links, AI-programming handoff docs, maintainer onboarding docs, architecture/module documentation, flowcharts/architecture diagrams for modules, or similar project functional-module整理/功能模块文档.
---

# Project Module Docs

## Goal

Create a documentation set that helps future AI coding agents, new maintainers, and beginners understand a repository by feature modules, not just folders. The output must include one parent overview document, module index pages when modules are split, detailed child/submodule documents, and Draw.io diagram artifacts for architecture, flows, lifecycles, and state machines. The standard is design-level understanding: a future agent should be able to explain why the system is shaped this way, trace real data/state transitions, and safely change code from source evidence.

## Default Output

If the user does not specify a location, write to:

```text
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

Use the user's language. For Chinese requests, write Chinese documentation.

## Strategy: Top-Down, Bottom-Up, Then Reconcile

Use a divide-and-conquer workflow. Do not choose a pure "parent first" or pure "children first" approach:

1. **Top-down pass**: build a lightweight module map from entrypoints, routes, packages, domain terms, data stores, jobs, and integrations. Keep this pass shallow; its purpose is partitioning work.
2. **Bottom-up module deep dives**: investigate each module independently from source evidence. This is where most detail belongs.
3. **Reconciliation pass**: update the parent tree, cross-module links, reading order, and diagrams using facts discovered in child modules.

This hybrid order controls context better than writing the parent first, while avoiding the fragmentation that happens when child docs are written without a shared map.

## Context Control And Delegation

Keep the main agent's context small and evidence-oriented. The main agent coordinates; it should not personally hold every module's source details.

Main agent owns:

- Repository inventory, candidate module map, ownership ledger, diagram manifest, final parent README, consistency checks, and validation.
- Cross-module decisions such as merging/splitting modules, recursive submodule decomposition, numbering, naming, reading order, and doc coverage.
- Final synthesis from subagent evidence summaries. Do not paste all subagent raw findings into the final docs; compress them into the ledger and child docs.

Subagent use rules:

- Use subagents when the repository has more than 4 substantial modules, when modules are independent, or when one module needs deep tracing across many files.
- Give each subagent exactly one bounded module, one end-to-end flow, or one discovery question. Do not assign multiple unrelated modules to the same subagent.
- Target workload per subagent: 1 module/submodule, 3-10 source files, or 1 cohesive flow. Split the task if it needs more than about 12 important files, more than 2 runtime domains, or more than 2 diagrams.
- Ask subagents for an evidence summary, entrypoints, call chain, state/config, error behavior, tests, diagram nodes/edges, and risks. Do not ask them to write broad parent docs or finalize all Markdown.
- Prefer short source-file shortlists and `rg` patterns over full directory dumps. A subagent may expand its own search only inside the assigned scope.
- If a subagent reports that the assigned module is too broad, split it before writing docs. If two subagents report the same files and lifecycle, merge those modules before finalizing.

Maintain these compact ledgers in the main context:

- **Module ledger**: module number, name, owned files/patterns, entrypoints, dependencies, child/submodule docs, diagram files, status, unresolved questions.
- **Coverage ledger**: every candidate module mapped to one child doc or a module index plus submodule docs, every doc linked from its parent, every diagram linked from at least one doc.
- **Diagram manifest**: diagram purpose, source `.drawio`, exported `.drawio.png` preview, owner module, Markdown embed location, validation status, and any unresolved export issue.

## Workflow

### 1. Discover The Repository

Use static analysis only unless the user explicitly asks to run the app. Prefer `rg`, `rg --files`, `find`, `sed`, and `git status`.

Collect:

- Project type, runtime, frameworks, and build tool.
- Source tree and package/module boundaries.
- Controllers/routes/entrypoints/CLI commands/event handlers.
- Services/use cases/domain logic.
- Persistence entities/repositories/migrations/storage keys.
- Config files, schedulers, queues, background jobs, integrations.
- Tests that reveal behavior, fixtures, mocks, and edge cases.
- Existing docs/specs that may describe intended architecture.
- Dirty git status, so edits do not accidentally overwrite user changes.

Do not trust existing docs blindly. If existing docs conflict with source, document according to current source and mention important drift only when useful.

### 2. Derive Feature Modules

Group by user-visible or operator-visible capability rather than source directory alone.

Good module boundaries:

- Request entry and protocol adaptation.
- Authentication/user/API key management.
- Model/config registry.
- Routing/load balancing/provider adaptation.
- Queue/async/streaming/cache.
- Quota/rate limit/usage reporting.
- Kubernetes deployment/service discovery.
- Scaling/resource governance/prewarm.
- Infrastructure/config/observability/error handling.

Adjust to fit the repository. Avoid too many tiny top-level modules; 6-12 feature modules is usually right. Merge modules that share the same lifecycle and split modules that have different owners, state machines, or failure modes. If a top-level module is still too broad to explain deeply, keep it as a module index and recursively split it into submodule implementation docs.

### 2.5 Recursively Split Oversized Modules

The purpose is detailed implementation explanation, not preserving a flat module list. Split a module into submodule docs when any of these are true:

- It owns more than about 10 important source files or 3 cohesive implementation areas.
- It has separate API, worker, persistence, integration, state-machine, or configuration lifecycles.
- Its business flow diagram would exceed about 12 nodes, 18 edges, or 3 visual layers.
- Its `详细实现逻辑` would become a long survey instead of a precise explanation of algorithms, branches, state, and failure behavior.
- One subagent cannot analyze it within the normal workload limit.

When splitting:

- Create `modules/NN-module-name/README.md` as the module index and put submodule docs under that directory, for example `modules/03-routing/01-provider-selection.md`.
- The module index is not a stub. It must summarize scope, link every submodule doc, embed an overview Draw.io diagram, and explain the module's design spine: submodule call order, shared state, cross-submodule contracts, lifecycle boundaries, common modification entrypoints, and failure modes.
- Each submodule doc follows the full child document standard: source links, detailed implementation logic, embedded Draw.io business flow diagram, AI coding tips, and risks.
- Number submodules locally within the module directory. Keep top-level numbering stable.
- Delegate each submodule as its own subagent scope when using subagents.

### 3. Plan Diagrams With `drawio-skill`

Use `drawio-skill` for diagrams whenever the documentation explains 3+ components, a multi-step flow, a lifecycle/state machine, deployment topology, data movement, or cross-module relationships.

Required diagrams unless the repository is very small:

- Overall architecture diagram in `diagrams/architecture.drawio` and exported PNG.
- Main end-to-end request/data flow diagram in the parent README.
- One business flow diagram for every child module or submodule marked `write`, saved as `diagrams/NN-module-flow.drawio` or `diagrams/NN-MM-submodule-flow.drawio` plus exported PNG, and embedded directly in that Markdown file.
- Additional per-module diagrams for state machines, queues, retries, scaling, provider fallback, caching, or deployment interactions when the business flow diagram would become too crowded.

Diagram rules:

- Final documentation must use Draw.io artifacts only: every diagram has a `.drawio` source and exported `.drawio.png` preview. Do not leave Mermaid diagrams in final Markdown.
- Export PNGs with embedded diagram XML when possible, using the double extension form `name.drawio.png`.
- Link diagrams from Markdown with relative links. Every Markdown image that points to `.drawio.png` must be followed immediately by a link to the editable `.drawio` source.
- Keep diagrams factual: every node and edge should correspond to source files, configs, runtime components, state transitions, runtime messages, or observed behavior.
- In parent READMEs, embed architecture, main request/data flow, and important lifecycle/state diagrams. In child docs, embed the module business flow PNG near the flow it explains, not as decoration.
- Keep each diagram focused. Split diagrams with more than about 12 nodes, 18 edges, or 3 visual layers into separate architecture/flow/state diagrams.
- Use predictable layouts: architecture diagrams usually left-to-right by runtime tier; request/data flows left-to-right or top-to-bottom; state machines top-to-bottom by lifecycle.
- Allocate enough spacing before generating Draw.io XML: at least 220px horizontal and 130px vertical spacing between peer nodes, 40px internal padding in containers, and wider nodes for long labels.
- Before export, inspect XML for invalid comments, unescaped `&`, missing root cells, duplicate ids, edges without `<mxGeometry relative="1" as="geometry" />`, and edges pointing to missing source/target ids.
- After export, visually inspect or mechanically check the PNG. Fix overlapping nodes, clipped labels, off-canvas nodes, crossing edges, stacked connectors, and blank exports before linking the image from docs.
- If draw.io export fails after two repair attempts, do not silently replace it with Mermaid. Keep the `.drawio` source, document the export failure in the manifest/final response, and continue only if the user accepts the incomplete diagram artifact.

### 4. Deep-Dive Each Child Module

Each child module must be based on source evidence, not class lists. For every important module, identify:

- Entry points and exact inputs/outputs.
- Main call chain and branch conditions.
- Algorithms, formulas, thresholds, priority rules, and fallback rules.
- State transitions, terminal states, storage lifecycle, cache keys, queue topics, or persisted records.
- Config values, feature flags, environment variables, and defaults that alter behavior.
- Error handling, retries, timeouts, idempotency, and dependency failure behavior.
- Cross-module side effects and shared abstractions.
- Tests that prove behavior or expose intended contracts.
- Known mismatch between design intent and actual code.

If a module lacks one of these dimensions, explicitly say it is not present in the current source rather than inventing it.

### 4.5 Explain Design, Not Just Code Paths

Optimize for complete design understanding, especially for beginners and future AI agents. Add these explanations when relevant:

- **Design mental model**: what problem the module solves, why the boundary exists, and what tradeoff the current design makes.
- **Lifecycle/state model**: object/request/job/cache/block states, who transitions them, and terminal/error states.
- **Data object flow**: important objects, producers, consumers, ownership, mutation points, and serialization boundaries.
- **Concurrency/process model**: processes, threads, async tasks, queues, CUDA streams, distributed ranks, locks, barriers, and backpressure.
- **Contracts and invariants**: assumptions between modules that must remain true for correctness or performance.
- **Modification playbook**: where to start for common changes, what sibling modules and tests to inspect, and what failure modes to watch.
- **Configuration impact chain**: config/env/platform fields that alter algorithms, storage layout, graph capture, kernels, or external integrations.


### 5. Run A Coverage Reconciliation Before Writing

Before writing final docs, reconcile module coverage:

- Every candidate module in the module ledger must be marked `write`, `split into <submodules>`, `merge into <module>`, or `drop because <reason>`.
- Every substantial entrypoint, job, queue, integration, data store, and config domain must appear in at least one module's `owned files/patterns` or `dependencies`.
- Every module marked `write` must have exactly one child doc path, at least one source evidence link, and a business flow diagram decision (`drawio embedded`, `drawio export issue documented`, or `no diagram because trivially small`).
- Every module marked `split` must have a module index path, at least two submodule doc paths, and a coverage row for each submodule.
- Default to `drawio embedded`; `no diagram because trivially small` is only acceptable for modules with no meaningful internal flow, no branching, and no cross-module call.
- If any module or submodule is missing its doc, source evidence, or required embedded business flow diagram, stop and create it before final validation.

### 6. Build The Parent Document

The parent `README.md` must include:

- Project overall function and positioning.
- Global design mental model: runtime boundaries, key constraints, and why the architecture is shaped this way.
- A tree-shaped module overview.
- A table linking every child module document, including module index pages for modules split into submodules.
- Links to overall architecture, request/data flow, lifecycle/state, and major cross-module diagrams.
- Main end-to-end flows summarized at the cross-module level.
- Key data objects and state transitions across modules.
- Process/concurrency boundaries such as API vs engine process, workers, threads, queues, streams, ranks, and external systems.
- Recommended reading order and AI handoff routes for common modification goals.
- Documentation maintenance rules.

Keep the parent concise but design-complete. Detailed algorithms belong in child files; global contracts and mental models belong in the parent.

### 7. Build Each Child Or Submodule Document

Each child or submodule document must include these sections unless clearly irrelevant. If a module was split, its `README.md` acts as an index and each submodule doc carries the detailed implementation explanation:

- `模块定位`: what this module owns and why it exists.
- `相关实现代码链接`: clickable links to concrete source files. Include controllers, services, models, config, migrations, scripts, templates, tests, and diagrams if present.
- `功能边界`: what the module does and does not own.
- `核心数据结构与配置`: key data types, records, config, env vars, storage keys, defaults.
- `实现思想`: architectural approach and why it is shaped that way.
- `详细实现逻辑`: real algorithms, state machines, branch conditions, data transformations, lifecycle steps, retry/error behavior, and fallback logic.
- Flow sections when helpful, such as request flow, queue state flow, scaling flow, cache read/write flow, auth flow.
- `业务流程图`: embed the module business flow `.drawio.png` directly in Markdown and link the editable `.drawio` source immediately below it.
- `补充架构图/状态图`: add extra Draw.io diagrams when the module has state machines, async queues, retries, scaling, provider fallback, caching, deployment interactions, or cross-process/rank communication.
- `与其他模块的关系`: cross-module dependencies with links to sibling docs.
- `AI 编程提示`: concrete guidance for future code changes, including safe extension points and files to inspect first.
- `维护风险`: known risks, partial implementations, design/code drift, missing hooks, surprising behavior, missing tests.

Do not paste code blocks from the source unless the user asks. Explain implementation logic in prose, formulas, tables, and diagrams, and link to the source files.

### 8. Source Link Requirements

Links are part of the deliverable, not decoration.

- Use Markdown links, not plain paths.
- Link to concrete files rather than broad folders when possible.
- Keep link labels meaningful, for example `扩缩容稳定器` rather than only `ScalingStabilizer.java`.
- For child docs in `docs/feature-modules/modules/`, repo-root links normally start with `../../../`.
- Validate relative links by resolving them from each document location.

Example:

```markdown
- 扩缩容稳定器：[ScalingStabilizer.java](../../../src/main/java/com/example/aigateway/scaling/ScalingStabilizer.java)
```

### 9. Implementation Detail Standard

Child docs are not complete if they only list classes. A complete child module explains how behavior actually happens:

- `入口`: who calls it, with what data, and which file/function receives control first.
- `路径`: the normal path and important alternate branches.
- `状态`: what data is read/written, persisted, cached, queued, or emitted.
- `规则`: formulas, thresholds, ordering, matching, fallback, retries, and terminal conditions.
- `失败`: exceptions, validation failures, downstream outages, timeouts, and recovery.
- `协作`: which sibling modules are called and what contract is assumed.
- `证据`: source links and tests that support the explanation.

For example, for a scaling module, document metric sources, weight formula, thresholds, smoothing/debounce logic, step calculation, scale-down safety checks, Kubernetes execution, post-scale hooks, and current gaps or non-wired methods.

## Useful Reference

For reusable parent/child skeletons, diagram placement, and subagent handoff templates, see [references/doc-structure.md](references/doc-structure.md).

## Validate

After writing:

- List generated files.
- Check line counts or skim enough to catch blank/stub docs.
- Search for stale TODO placeholders.
- Verify the parent index links to every child doc and every child doc links back to the parent.
- Compare the module ledger against generated `modules/*.md` and `modules/*/*.md`; no module or submodule marked `write` may be missing.
- Check all Markdown links resolve locally.
- Check every child module and submodule embeds a business flow diagram image, and that the embedded image points to an existing `.drawio.png` preview.
- Check every `.drawio.png` image reference in Markdown is immediately paired with a link to the editable `.drawio` source.
- Check no final Markdown contains Mermaid fences or Mermaid syntax such as `flowchart TD` or `stateDiagram-v2`.
- Check all expected `.drawio` and `.drawio.png` diagram files exist; if an export failed, document the exact file and failure in the final response.
- For every `.drawio`, verify XML parses; for every PNG, skim visually or mechanically check for overlapping nodes, clipped labels, blank exports, and unreadably narrow diagrams.
- Run `git status --short` for the documentation path.

Do not run app tests for documentation-only tasks unless the user asks.
