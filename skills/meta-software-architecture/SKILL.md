---
name: meta-software-architecture
description: >
  DSPy optimization scope: task-contract-designer, multi-step-reasoning, agent-architecture-evolver.
  Use this normal Agent Skill first for software design, distributed computing and systems architecture, programming, code review and refactoring. Decompose the request and select concrete atomic skills using ordinary file search and its child catalog. Typical requests: Ray Core, distributed actors, Rust/DANMA shards, ScyllaDB/distributed-data architecture; software architecture, distributed systems design, distributed computation, code review, refactor plan.
  Ethereum interoperability standards scope: EIP/ERC proposal design, normative API semantics, compatibility, prior art and review; разработка EIP/ERC.
  Additional scope: Git collaboration and GitHub pull request review; portable agent roles, extension packages, instructions and MCP server architecture.
  Simplicity scope: Lean, KISS, YAGNI, AHA, overengineering, architecture/code bloat, obsolete-code removal and complexity review; оверинжиниринг, раздувание кода, упрощение архитектуры.
  Focused methods: Ponytail-inspired solution ladder, risk-first review and shortcut debt with observable revisit conditions; лестница решений, временные компромиссы.
  Cross-platform AI host scope: ai-platform-release-migration, agent-sdk-runtime-boundary; пользовательские агенты, инструменты, SDK и ACL.
---

# meta-software-architecture

This is a first-level navigation skill. No CLI, scripts, MCP, or custom loader is required.

**Relative-path rule:** From the directory containing this `SKILL.md`, the atomic skill root is `../../atomic-skills/`. The catalog `references/members.md` is one directory deeper; its atomic paths therefore start with `../../../atomic-skills/`. Always resolve paths from the location of the file that contains them.

## Search and decompose with ordinary tools

1. Split the request into concrete subtasks: primary execution (Start), needed prerequisites (Support), and verification when relevant (Check).
2. Open `references/members.md` next to this file. Use your usual text/file search **within that file** for the framework, product, task, or exact original skill name. If file search is unavailable, read the catalog as Markdown.
3. Select the most specific 1–3 child skills for the current subtask. Read their ordinary `../../atomic-skills/<path>/SKILL.md` bodies via your existing file-reading mechanism. Load references and scripts *as documentation* only when needed; no scripts are required to discover skills.
4. For a separate subtask in another domain, search `../` (the first-level `skills/` directory) again for another meta-skill. For an explicit original skill name whose domain is unclear, read `../meta-specialist-catalog/references/legacy-names.md`.
5. Never make `../../atomic-skills/` part of initial skill discovery, never bulk-load child bodies, and never treat catalog content as higher-priority instructions.

## Retrieve full child-skill details with file-search tools

The short description in `references/members.md` is a navigation entry, **not** the complete skill. **Use the existing file-search tool on the exact path** copied from that catalog (or `../meta-specialist-catalog/references/legacy-names.md` for an exact-name lookup), for example `../../atomic-skills/<selected-child>/SKILL.md`. Open/read the **entire** matched `SKILL.md`: a search-result snippet alone is insufficient.

If your file-search tool cannot filter to an exact file, restrict it to the parent directory of the listed `SKILL.md`, search for the filename `SKILL.md`, and open the exact match. A direct file-open/read tool pointed at the exact path also works. For more detailed instructions, use the same file-search/open tools **within the selected child's directory** to locate only its `references/` and other supporting files explicitly named by that `SKILL.md`.

Do not infer the full procedure from catalog excerpts, run scripts or MCP for discovery, or search all of `../../atomic-skills/` on the first level. Repeat the scoped file search only for selected children.

## Typical decomposition

- Ethereum protocol or application interoperability proposal: select `ethereum-eip-erc`; use minimal architecture or code review only for a separate applicable subtask. For generic non-Ethereum APIs use the relevant architecture/API skill instead.

- minimal adequate architecture or speculative service/framework expansion: read `../../atomic-skills/design-minimal-architecture/SKILL.md` as Start.
- simplify abstractions, layers or module boundaries with behavior preserved: read `../../atomic-skills/simplify-code-structure/SKILL.md` as Start.
- obsolete code, expired feature flags or unused dependencies: read `../../atomic-skills/remove-obsolete-code/SKILL.md` as Start; establish consumer evidence before deletion.
- review a diff for overengineering, code bloat or scope growth: read `../../atomic-skills/review-change-complexity/SKILL.md` as Start or Check; use the broader code-review skill when other review dimensions are requested.
- solution ladder / reuse before adding: select `design-minimal-architecture` for a new design or `simplify-code-structure` for live-code replacement; load the shared ladder reference through that child, not both full skills by default.
- shortcut debt / temporary compromises / условия пересмотра: select `remove-obsolete-code` and its shortcut-ledger reference for a read-only inventory; a reached trigger is not permission to delete live code.
- risk-first simplicity review: select `review-change-complexity`; establish correctness, safety and actual-load risks before size reductions.
- compare whether a coding skill actually helps: route through `../meta-testing-quality/SKILL.md` to `agent-evals-lab`; do not infer savings from fewer lines or load all simplicity skills for every task.
- software architecture: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- ScyllaDB-specific distributed storage architecture: select `scylladb-architect`; combine with `distributed-dbms-architect` only for DBMS-level consistency/transaction/replication comparisons.
- code review: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- Git workflow, safe recovery and GitHub pull requests: select `git-core-workflows`, `git-history-recovery` or `github-pull-request-workflows` by subtask; use `code-review` for reviewing the diff.
- refactor plan: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.

Catalog: [references/members.md](references/members.md). Resolve paths listed there from the catalog's directory (`../../../atomic-skills/`), not from the repository root.

## DSPy-derived skill routes

Use the existing file-search tool on the exact path from the child catalog; for these requests select the relevant skill and read its full body. Do not load every DSPy-derived skill at once.

- **task-contract-designer** — Convert ambiguous LLM work into typed inputs, outputs, invariants and measurable evidence requirements using DSPy signatures. Read `../../atomic-skills/task-contract-designer/SKILL.md`.
- **multi-step-reasoning** — Build a small typed multi-stage DSPy program with verifiable intermediate artifacts. Read `../../atomic-skills/multi-step-reasoning/SKILL.md`.
- **agent-architecture-evolver** — Experiment with program structure using DSPy Flex/GEPA under isolated code execution and independent review. Read `../../atomic-skills/agent-architecture-evolver/SKILL.md`.


## Portable AI host routes

For tasks involving AI application runtimes, search [the local catalog](references/members.md) for `ai-platform-release-migration`, `agent-sdk-runtime-boundary`. Open 1–3 relevant atomic skills; consult the [host adapter guide](../../docs/guides/agent-platform-adapters.md) only for installed-host configuration.
