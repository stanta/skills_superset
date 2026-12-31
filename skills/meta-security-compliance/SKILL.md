---
name: meta-security-compliance
description: >
  Use this normal Agent Skill first for application security, authentication, vulnerability review and privacy. Decompose the request and select concrete atomic skills using ordinary file search and its child catalog. Typical requests: threat model, authentication, security audit. Also covers Rust unsafe, FFI, RustSec advisories and Cargo dependency policy.
  Additional scope: TON smart contract audits, asynchronous message safety, replay, Jetton identity, gas and asset conservation; GitHub Actions supply-chain and workflow security; channel access policy, agent security orchestration and hook enforcement.
  App Store scope: App Store privacy declarations, SDK manifests, tracking, account deletion and conditional store compliance.
  Cross-platform AI host scope: ai-platform-identity-acl, agent-integration-security-review, agent-sandbox-multimodal, mcp-tool-authorization; пользовательские агенты, инструменты, SDK и ACL.
---

# meta-security-compliance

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

- threat model: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- authentication: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- security audit: select a matching Start skill from `references/members.md`; add Support or Check only if the task requires it.
- TON smart contract security: use `../../atomic-skills/ton-smart-contract-developer/SKILL.md` and its security reference for threat modeling, asynchronous state transitions, bounce/replay, asset conservation, gas and release verification.
- GitHub Actions or CI supply-chain security: select `github-actions-devsecops`; add a threat-model or code-scanning specialist only for relevant findings.

- Rust security or unsafe review: select `rust-engineer` for unsafe/FFI invariants and RustSec/Cargo dependency checks; add a threat-model or security-review specialist for the wider attack surface.

Catalog: [references/members.md](references/members.md). Resolve paths listed there from the catalog's directory (`../../../atomic-skills/`), not from the repository root.

## Apple App Store publishing

For App Store submission-specific policy gates, follow `../../atomic-skills/apple-app-store-publishing/SKILL.md` through meta-mobile-desktop or meta-devops-cloud. Add this domain's specialists for privacy or regulatory findings. This is a cross-domain route, not a third catalog ownership assignment.


## Portable AI host routes

For tasks involving AI application runtimes, search [the local catalog](references/members.md) for `ai-platform-identity-acl`, `agent-integration-security-review`, `agent-sandbox-multimodal`, `mcp-tool-authorization`. Open 1–3 relevant atomic skills; consult the [host adapter guide](../../docs/guides/agent-platform-adapters.md) only for installed-host configuration.
