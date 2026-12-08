---
name: meta-backend-services
description: >
  Use this normal Agent Skill first for backend APIs, databases, cache, data services and server applications. Decompose the request and select concrete atomic skills using ordinary file search and its child catalog. Typical requests: REST and GraphQL APIs, database queries, ScyllaDB architecture/operations, server integration. Also covers Rust/Tokio services, WebSocket backpressure and graceful shutdown.
  Simplicity scope: backend overengineering, YAGNI/AHA, modular monolith decisions, abstraction and layer bloat; упрощение бэкенда, раздувание архитектуры.
  Cross-platform AI host scope: ai-platform-backup-recovery, ai-platform-deployment-config, ai-platform-identity-acl, agent-openapi-tools, agent-service-api-integration, agent-workflow-approval-state, mcp-tool-authorization; пользовательские агенты, инструменты, SDK и ACL.
---

# meta-backend-services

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

- backend architecture with minimal operational complexity: read `../../atomic-skills/design-minimal-architecture/SKILL.md`; add a database or API specialist only for an applicable constraint.
- behavior-preserving simplification of backend layers or abstractions: read `../../atomic-skills/simplify-code-structure/SKILL.md`; route obsolete-code deletion or independent complexity review through `../meta-software-architecture/SKILL.md`.
- REST and GraphQL APIs: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- database queries: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- ScyllaDB schema, tablets, consistency, drivers, compaction or cluster operations: select `scylladb-architect`; add `distributed-dbms-architect` only when broader DBMS trade-offs or correctness protocols are part of the task.
- server integration: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.

- Rust or Tokio backend: select `rust-engineer` for service implementation, cancellation, backpressure and WebSocket protocols; add an API or database specialist if required.

Catalog: [references/members.md](references/members.md). Resolve paths listed there from the catalog's directory (`../../../atomic-skills/`), not from the repository root.


## Portable AI host routes

For tasks involving AI application runtimes, search [the local catalog](references/members.md) for `ai-platform-backup-recovery`, `ai-platform-deployment-config`, `ai-platform-identity-acl`, `agent-openapi-tools`, `agent-service-api-integration`, `agent-workflow-approval-state`, `mcp-tool-authorization`. Open 1–3 relevant atomic skills; consult the [host adapter guide](../../docs/guides/agent-platform-adapters.md) only for installed-host configuration.
