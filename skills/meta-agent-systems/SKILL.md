---
name: meta-agent-systems
description: >
  DSPy optimization scope: task-contract-designer, prompt-optimizer, few-shot-learning, self-refinement, long-context-research, rag-optimizer, tool-use-optimizer, multi-step-reasoning, model-cost-optimizer, agent-architecture-evolver.
  Use this normal Agent Skill first for LLM agents, context, MCP, prompting and agent orchestration. Decompose the request and select concrete atomic skills using ordinary file search and its child catalog. Typical requests: agent memory and context, agent skill routing, MCP tool orchestration. Russian queries: LLM агенты; маршрутизация скиллов; оптимизация контекста.
  Additional scope: portable agent skills, runtime adapters, MCP apps, lifecycle hooks, subagents, instruction files and session telemetry.
  Cross-domain scope: AI-generated or multiagent overengineering and code bloat; раздувание кода ИИ-агентами.
  Evaluation scope: baseline/current/candidate coding-skill comparisons, Ponytail-inspired comparative trials, actual skill-loading evidence; сравнительные испытания скиллов.
  Cross-platform AI host scope: ai-platform-capacity-cost, agent-openapi-tools, agent-sandbox-multimodal, agent-sdk-runtime-boundary, agent-service-api-integration, agent-workflow-approval-state, llm-provider-compatibility-gate, mcp-tool-authorization, rag-content-access-lifecycle; пользовательские агенты, инструменты, SDK и ACL.
---

# meta-agent-systems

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

- AI-generated or multiagent overengineering/code bloat: open `../meta-software-architecture/SKILL.md`, then select `design-minimal-architecture`, `simplify-code-structure`, `remove-obsolete-code` or `review-change-complexity` by the required result. Load only the selected child for the current subtask; use agent orchestration skills only when coordination itself needs changing.
- comparative coding-skill trials: read `../../atomic-skills/agent-evals-lab/SKILL.md` and its comparison protocol; compare baseline/current/candidate with isolated loading and correctness/completeness gates before efficiency. Structural CI is not behavioral evidence.
- author or revise a portable skill: select `agent-skill-development`; use its handoff to the comparison protocol when measuring the revision, without requiring a new runtime or loading the entire simplicity suite.
- agent memory and context: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- agent skill routing: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- MCP tool orchestration: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.

Catalog: [references/members.md](references/members.md). Resolve paths listed there from the catalog's directory (`../../../atomic-skills/`), not from the repository root.

## DSPy-derived skill routes

Use the existing file-search tool on the exact path from the child catalog; for these requests select the relevant skill and read its full body. Do not load every DSPy-derived skill at once.

- **task-contract-designer** — Convert ambiguous LLM work into typed inputs, outputs, invariants and measurable evidence requirements using DSPy signatures. Read `../../atomic-skills/task-contract-designer/SKILL.md`.
- **prompt-optimizer** — Optimize a measured LLM task's instructions and demonstrations offline with GEPA or MIPROv2. Read `../../atomic-skills/prompt-optimizer/SKILL.md`.
- **few-shot-learning** — Choose and validate demonstrations with LabeledFewShot and BootstrapFewShot without changing model weights. Read `../../atomic-skills/few-shot-learning/SKILL.md`.
- **self-refinement** — Use bounded candidate search and feedback-based correction (BestOfN, Refine) for verifiable outputs. Read `../../atomic-skills/self-refinement/SKILL.md`.
- **long-context-research** — Research large document corpora with RLM-style programmatic exploration, bounded subcalls and source-located synthesis. Read `../../atomic-skills/long-context-research/SKILL.md`.
- **rag-optimizer** — Improve retrieval-augmented generation with separate retrieval, grounding, answer-quality and efficiency metrics. Read `../../atomic-skills/rag-optimizer/SKILL.md`.
- **tool-use-optimizer** — Evaluate agent tool selection, argument construction and bounded recovery with ReAct or approved MCP adapters. Read `../../atomic-skills/tool-use-optimizer/SKILL.md`.
- **multi-step-reasoning** — Build a small typed multi-stage DSPy program with verifiable intermediate artifacts. Read `../../atomic-skills/multi-step-reasoning/SKILL.md`.
- **model-cost-optimizer** — Choose model routing and optimizer configurations that meet measured quality/safety floors at lower complete lifecycle cost. Read `../../atomic-skills/model-cost-optimizer/SKILL.md`.
- **agent-architecture-evolver** — Experiment with program structure using DSPy Flex/GEPA under isolated code execution and independent review. Read `../../atomic-skills/agent-architecture-evolver/SKILL.md`.


## Portable AI host routes

For tasks involving AI application runtimes, search [the local catalog](references/members.md) for `ai-platform-capacity-cost`, `agent-openapi-tools`, `agent-sandbox-multimodal`, `agent-sdk-runtime-boundary`, `agent-service-api-integration`, `agent-workflow-approval-state`, `llm-provider-compatibility-gate`, `mcp-tool-authorization`, `rag-content-access-lifecycle`. Open 1–3 relevant atomic skills; consult the [host adapter guide](../../docs/guides/agent-platform-adapters.md) only for installed-host configuration.
