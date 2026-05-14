# Documentation Structure Reference

Use this as a skeleton. Adapt module names, flows, and diagrams to the repository. Prefer concise parent docs and detailed child docs.

## Parent README Skeleton

````markdown
# <Project> 功能模块总览

本文档面向后续 AI 编程与代码维护者，按功能域整理项目。

## 项目整体功能

<1-3 paragraphs describing what the system does, who uses it, and its main runtime shape.>

## 功能模块树

```text
Project
├── 01. <module>
├── 02. <module>
└── ...
```

## 模块文档索引

| 模块 | 详细文档 | 核心职责 | 主要入口 | 拆分状态 | 关键风险 |
| --- | --- | --- | --- | --- | --- |
| <module> | [file](modules/file.md) | <responsibility> | <route/job/service> | single / split | <risk or -> |

## 总体架构图

![总体架构](diagrams/architecture.drawio.png)

可编辑源文件：[architecture.drawio](diagrams/architecture.drawio)

## 主要运行链路

![主链路](diagrams/main-flow.drawio.png)

<Summarize the flow in 5-8 bullets. Keep algorithm details in child docs.>

## 跨模块关系

| 上游模块 | 下游模块 | 交互方式 | 数据/协议 | 失败影响 |
| --- | --- | --- | --- | --- |
| <A> | <B> | <call/event/read/write> | <payload/config/state> | <impact> |

## 维护者阅读顺序

1. ...

## 文档维护约定

- Parent doc owns tree/index/cross-module flow.
- Child docs own implementation logic/source links/risks.
- Diagrams must be updated with behavior changes that alter component relationships, major branches, or data/state flow.
````

## Split Module Index Skeleton

Use this when a top-level module is too large and must be split into submodule docs.

````markdown
# 03. <大模块名>

[返回总览](../../README.md)

## 模块定位

<What the top-level module owns and why it must be split.>

## 子模块索引

| 子模块 | 文档 | 负责范围 | 主要入口 | 业务流程图 |
| --- | --- | --- | --- | --- |
| 01. <submodule> | [01-submodule.md](01-submodule.md) | <scope> | <entrypoint> | [drawio](../../diagrams/03-01-submodule-flow.drawio) |

## 模块总览业务流程图

![<大模块业务流程图>](../../diagrams/03-module-flow.drawio.png)

可编辑源文件：[03-module-flow.drawio](../../diagrams/03-module-flow.drawio)

## 子模块协作关系

| 上游子模块 | 下游子模块 | 交互点 | 数据/状态 | 修改影响 |
| --- | --- | --- | --- | --- |
| <A> | <B> | <file/function/topic> | <contract> | <impact> |

## 阅读顺序

1. ...

## 维护风险

- <Risks that span submodules.>
````

## Child/Submodule Skeleton

````markdown
# 01. <模块名或子模块名>

[返回总览](../README.md)

<!-- If this file is under modules/NN-large-module/, use: [返回模块索引](README.md) and [返回总览](../../README.md). Source links from nested submodule docs usually start with ../../../../ instead of ../../../. Diagram links usually start with ../../diagrams/ instead of ../diagrams/. -->

## 模块定位

<What the module owns, why it exists, and what user/operator capability it supports.>

## 相关实现代码链接

### 入口与协议

- <role>：[File.java](../../../path/to/File.java)

### 核心逻辑

- <role>：[Service.java](../../../path/to/Service.java)

### 数据结构、配置与持久化

- <role>：[config.yml](../../../path/to/config.yml)

### 测试与样例

- <role>：[ServiceTest.java](../../../path/to/ServiceTest.java)

### 图表

- 业务流程图源文件：[01-module-flow.drawio](../diagrams/01-module-flow.drawio)
- 业务流程图预览：![业务流程图](../diagrams/01-module-flow.drawio.png)

<!-- For nested submodule docs, use ../../diagrams/NN-MM-submodule-flow.drawio and ../../diagrams/NN-MM-submodule-flow.drawio.png. -->

## 功能边界

### 模块负责

- ...

### 模块不负责

- ...

## 核心数据结构与配置

| 类型 | 名称 | 位置 | 作用 | 默认/关键值 | 影响 |
| --- | --- | --- | --- | --- | --- |
| Config | <name> | [file](../../../path) | <purpose> | <default> | <behavior change> |
| State | <name> | [file](../../../path) | <purpose> | <lifecycle> | <reader/writer> |

## 实现思想

<Architectural approach, invariants, and why the code is shaped this way.>

## 详细实现逻辑

### 入口与调用链

1. <Entrypoint receives input.>
2. <Service validates/transforms.>
3. <Downstream module/storage is called.>

### 关键分支与规则

| 条件 | 代码位置 | 行为 | 后续影响 |
| --- | --- | --- | --- |
| <condition> | [file](../../../path) | <branch behavior> | <side effect> |

### 状态流转

| 起始状态 | 触发条件 | 目标状态 | 持久化位置 | 失败处理 |
| --- | --- | --- | --- | --- |
| <state> | <event> | <state> | <store> | <fallback> |

### 异常、重试与降级

- <Validation failure>: <behavior and caller-visible result>.
- <Dependency failure>: <retry/fallback/terminal behavior>.

## 业务流程图

![<模块业务流程图>](../diagrams/01-module-flow.drawio.png)

可编辑源文件：[01-module-flow.drawio](../diagrams/01-module-flow.drawio)

<!-- For nested submodule docs, use ../../diagrams/NN-MM-submodule-flow.drawio.png and ../../diagrams/NN-MM-submodule-flow.drawio. -->

<Explain the embedded business flow briefly. Every node should correspond to code/config/runtime components. If Draw.io export failed after repair attempts, embed a Mermaid fallback here and record the reason in the diagram manifest.>

## 补充架构图/状态图

<Add extra embedded Draw.io images only when the module has state machines, queues, retries, scaling, provider fallback, caching, or deployment interactions that would crowd the business flow diagram.>

## 与其他模块的关系

| 关系模块 | 方向 | 交互点 | 契约/数据 | 修改影响 |
| --- | --- | --- | --- | --- |
| [other](02-other.md) | 调用/被调用/共享状态 | <file/function/topic> | <contract> | <impact> |

## AI 编程提示

- 修改 <behavior> 前，先读 <file>、<test>、<config>。
- 新增 <extension> 时，优先复用 <existing abstraction>。
- 注意 <risk/contract>，否则会影响 <module/flow>。

## 维护风险

- <Known gap, surprising behavior, partial wiring, weak test coverage, stale design doc, or hidden coupling.>
````

## Delegation Plan Template

Use this before launching subagents:

| Work item | Assigned scope | Files/patterns | Expected output | Max load | Split trigger |
| --- | --- | --- | --- | --- | --- |
| 01 | <single module, submodule, or flow> | <3-10 files/patterns> | evidence summary + diagram plan | 1 module/submodule / 1 flow | >12 important files, >2 domains, >2 diagrams |

Rules:

- One subagent should own one cohesive unit only: one feature module, one cross-module flow, or one discovery question.
- Do not assign "analyze all backend modules" or "write all child docs" to one subagent.
- If a module includes distinct API, async worker, and persistence lifecycles, split by lifecycle and reconcile later.
- If two scopes repeatedly reference the same entrypoints, state, and tests, merge them before final docs.

## Coverage Reconciliation Template

Run this before final writing and again before final validation:

| Candidate module/submodule | Decision | Doc path | Source evidence | Diagram decision | Parent linked | Status |
| --- | --- | --- | --- | --- | --- | --- |
| <module> | write / split / merge / drop | `modules/NN-name.md` or `modules/NN-name/README.md` | <links/patterns> | drawio embedded / mermaid fallback / trivially small | yes/no | planned/written/validated |
| <submodule> | write / merge / drop | `modules/NN-name/01-submodule.md` | <links/patterns> | drawio embedded / mermaid fallback / trivially small | yes/no | planned/written/validated |

No row may end with `planned` or `no` unless the final answer explicitly explains why. If a row is marked `split`, add one row for each submodule and validate those rows too.

## Recursive Split Triggers

Split a child module into submodule docs when:

- It has more than about 10 important source files or 3 cohesive implementation areas.
- It mixes API, worker, persistence, integration, state-machine, or configuration lifecycles.
- Its business flow diagram would exceed about 12 nodes, 18 edges, or 3 layers.
- Its detailed implementation section would become a broad summary instead of explaining concrete algorithms, branches, state, and failure behavior.
- One subagent reports the scope is too broad.

When split, the top-level module doc becomes an index and each submodule doc must still include source links, detailed implementation logic, embedded business flow diagram, AI coding tips, and risks.

## Draw.io Diagram Checklist

Use `drawio-skill` to create `.drawio` XML and export preview PNGs. For documentation deliverables, create these when applicable:

| Diagram | File | When to create | Must show |
| --- | --- | --- | --- |
| Overall architecture | `diagrams/architecture.drawio` | Most projects | runtime tiers, major modules, external systems, storage |
| Main flow | `diagrams/main-flow.drawio` | Any request/job/data pipeline | entrypoint, module sequence, data/state movement, failure exits |
| Module business flow | `diagrams/NN-module-flow.drawio` | Every child module marked `write` by default | business steps, entrypoints, decisions, persistence/cache/queue, cross-module calls |
| Submodule business flow | `diagrams/NN-MM-submodule-flow.drawio` | Every submodule marked `write` | local business steps, branches, state/config, error paths, parent-module interaction |
| Module state/architecture supplement | `diagrams/NN-state.drawio` or `diagrams/NN-architecture.drawio` | Lifecycle-heavy or integration-heavy modules | states, triggers, retries, deployment/runtime components |
| State machine | `diagrams/NN-state.drawio` | Lifecycle-heavy modules | states, triggers, terminal states, invalid/failed paths |

Quality bar:

- A diagram node must be traceable to a source file, config, runtime component, external dependency, or persisted state.
- A diagram edge label should name the call, event, data object, topic, config dependency, or failure path.
- Do not create decorative diagrams that repeat the module tree without adding flow or relationship information.
- Every child module Markdown must embed its business flow preview image directly with `![...](../diagrams/NN-module-flow.drawio.png)` and link the editable `.drawio` file next to it.
- Every submodule Markdown must embed its own business flow preview image directly, usually with `![...](../../diagrams/NN-MM-submodule-flow.drawio.png)`.

Reliability rules:

- Split large diagrams before XML generation: more than 12 nodes, 18 edges, or 3 layers usually needs multiple diagrams.
- Use a layout grid. Peer nodes need at least 220px horizontal spacing and 130px vertical spacing; containers need at least 40px padding.
- Use container parent/child coordinates for grouped modules. Do not simulate containers by placing nodes on top of a large background shape.
- Escape XML attribute values: `&amp;`, `&lt;`, `&gt;`, `&quot;`. Do not use `--` in XML comments.
- Every edge must include expanded geometry: `<mxGeometry relative="1" as="geometry" />`.
- Pin entry/exit points when a node has multiple connections, and add waypoints when an edge would cross a node.
- Export the PNG and inspect it before linking. Repair overlap, clipped labels, blank exports, off-canvas nodes, and stacked connectors.
- After two failed export/repair attempts, create a Mermaid fallback in the Markdown and record the Draw.io failure in the diagram manifest.

## Subagent Handoff Template

Give each subagent only one bounded module or one discovery question:

```text
Analyze module <name> in <repo>. Focus only on these files/patterns:
- <file or rg pattern>
- <file or rg pattern>

Return:
1. Module responsibility and boundaries.
2. Entrypoints and call chain.
3. Important branch conditions, state/config, errors/retries/fallbacks.
4. Cross-module dependencies.
5. Source links/tests that support the findings.
6. Suggested diagrams, with node/edge lists and whether Draw.io or Mermaid is safer.
7. Whether this task was too broad and should be split.
8. Risks or unclear behavior.

Do not write final docs. Keep the answer evidence-based and concise.
```

## Diagram Manifest Template

| Diagram | Owner | Source | Preview | Nodes/edges | Validation | Fallback |
| --- | --- | --- | --- | --- | --- | --- |
| architecture | parent | `diagrams/architecture.drawio` | `diagrams/architecture.drawio.png` | <count> | exported/checked/fixed | <none/mermaid reason> |
| 01 module business flow | `modules/01-name.md` | `diagrams/01-module-flow.drawio` | `diagrams/01-module-flow.drawio.png` | <count> | exported/checked/embedded | <none/mermaid reason> |
| 03-01 submodule business flow | `modules/03-name/01-submodule.md` | `diagrams/03-01-submodule-flow.drawio` | `diagrams/03-01-submodule-flow.drawio.png` | <count> | exported/checked/embedded | <none/mermaid reason> |

## Module Ledger Template

Keep this compact table in the main agent's notes while working:

| # | Module/submodule | Parent | Owned files/patterns | Entrypoints | Dependencies | Diagram | Status | Open questions |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | <name> | <root or module> | <paths> | <route/job/API> | <modules/systems> | <file> | planned/deep-dived/written/validated | <question> |

## Quality Bar

A child doc is too shallow if it only says "this service handles X." Improve it by answering:

- What is the exact input and output?
- What branch decides path A vs path B?
- What state is persisted and where?
- What happens when dependencies fail?
- What config changes behavior?
- What code path is shared with another module?
- Which tests demonstrate the behavior?
- Which diagram would help a future maintainer understand the flow faster?
- What is already implemented vs only partially wired?
