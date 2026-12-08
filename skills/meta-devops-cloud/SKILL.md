---
name: meta-devops-cloud
description: >
  DSPy optimization scope: ai-regression-gate.
  Use this normal Agent Skill first for deployment, cloud, CI/CD, infrastructure and observability. Decompose the request and select concrete atomic skills using ordinary file search and its child catalog. Typical requests: Ray clusters and KubeRay deployment;  GitLab CI/CD, production monitoring, cloud deployment. Russian queries: GitLab CI; деплой; мониторинг GlitchTip. Also covers Rust Cargo CI, MSRV and Tokio runtime observability.
  Additional scope: Git branching and safe history, GitHub pull requests and Actions security; agent command automation, channel deployment and MCP bundle packaging.
  Additional scope: Google Play app and game publication, release readiness, policy gates, Android signing, test tracks, submission automation and store optimization.
  App Store scope: App Store release pipelines, signing, App Store Connect, TestFlight, staged updates and release evidence.
  Cleanup scope: obsolete feature flags, unused dependencies and code/configuration bloat; удаление устаревшего кода.
  Cross-platform AI host scope: ai-platform-backup-recovery, ai-platform-capacity-cost, ai-platform-deployment-config, ai-platform-release-migration; пользовательские агенты, инструменты, SDK и ACL.
---

# meta-devops-cloud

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

- obsolete code, expired feature flags or dependency/configuration bloat: read `../../atomic-skills/remove-obsolete-code/SKILL.md`; establish usage, rollout and rollback constraints before removing anything.
- Google Play publication or update: read `../../atomic-skills/google-play-publishing/SKILL.md` as Start; select framework, security, payment or performance support only when applicable. No particular product or stack is assumed.

- Kubernetes/OpenShift/Helm/Lens: choose `kubernetes-specialist` for generic workload design; `openshift-operations` for SCC, Routes, Operators and cluster upgrades; `helm-release-engineering` for chart lifecycle and safe rollback; `lens-kubernetes-ide` for RBAC-aware interactive diagnosis. Combine only the children required by the subtask.

- GitLab CI/CD: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- Git branch/commit/recovery: select `git-core-workflows` or `git-history-recovery`; add `using-git-worktrees` only if isolated work is needed.
- GitHub PR governance and review: select `github-pull-request-workflows`; for Actions, trusted CI and deployment select `github-actions-devsecops`. For code review, select `code-review` via `meta-software-architecture`.
- production monitoring: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- cloud deployment: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.

- Rust CI or runtime operations: select `rust-engineer` for Cargo gates, pinned toolchains, MSRV, performance and runtime shutdown; add a deployment/observability specialist when needed.

Catalog: [references/members.md](references/members.md). Resolve paths listed there from the catalog's directory (`../../../atomic-skills/`), not from the repository root.

## Apple App Store publishing

For Apple release automation, start with `../../atomic-skills/apple-app-store-publishing/SKILL.md`. Add CI/security or observability children only where needed. Separate build, upload, review and release states; preserve signing secrets and public-release authorization.

## DSPy-derived skill routes

Use the existing file-search tool on the exact path from the child catalog; for these requests select the relevant skill and read its full body. Do not load every DSPy-derived skill at once.

- **ai-regression-gate** — Deterministically check quality, safety, provenance, cost and latency before independent release authorization. Read `../../atomic-skills/ai-regression-gate/SKILL.md`.


## Portable AI host routes

For tasks involving AI application runtimes, search [the local catalog](references/members.md) for `ai-platform-backup-recovery`, `ai-platform-capacity-cost`, `ai-platform-deployment-config`, `ai-platform-release-migration`. Open 1–3 relevant atomic skills; consult the [host adapter guide](../../docs/guides/agent-platform-adapters.md) only for installed-host configuration.
