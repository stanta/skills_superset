# Portable AI-platform skills: optional host adapters

The atomic skills in this family describe **portable engineering procedures**, not a promise that every
AI/chat platform exposes the same UI, API or SDK. For each installation first pin the host version,
confirm the feature in that revision, and use only that host's documented adapter. Recheck URLs,
configuration keys, defaults and upgrade notes before use. Do not copy example credentials.

## Adapter selection (platform-neutral)

| Desired behavior | First boundary to inspect | Fallback if absent |
| --- | --- | --- |
| Connect an existing model | Native provider/model settings | Small provider-compatible gateway |
| Connect an HTTP API | Native HTTP/OpenAPI tool/action | MCP adapter only if real protocol reuse needed |
| Connect an MCP server | Native MCP client, credentials, per-user permissions | Trusted application-side tool gateway |
| Human confirmation | Native approval/interrupt with durable state | External workflow service with saved approvals |
| Custom agent graph | Native graph/SDK host extension | Independent orchestration service behind a tool/API |
| Search user content | Built-in file search with verified ACL | Scoped RAG service with owner/tenant filters |
| Distribute skills | Native skill registry/import | Repo-based manifest and explicit agent instructions |

Do not build a parallel orchestration engine simply because the host SDK exists.
Prefer one safe read-only integration and a measured gap.

## Verified example: LibreChat (version-specific)

Examples below are **LibreChat-specific**, not portable API contracts. They derive from
official documentation and pinned repository source as inspected on 2026-12-08;
reconfirm against the installed release.

### Deployment, persistence and ACL

- Deployment commonly combines the API/UI, MongoDB, model/tool providers and optional RAG API
  (which may use PostgreSQL + pgvector). File/object storage and message search can be separate.
- Compare `librechat.yaml`, environment, deployment manifests and applicable admin config profiles.
  The effective configuration can depend on user, role and group.
- Permissions for application capabilities/agents are separate from authorization of individual
  MCP tools and from authorization of the underlying business records.
- An MCP server hidden by a supported config profile is not merely hidden in UI: access
  checks also affect tool discovery and execution. This does **not** substitute for checking
  record-level permissions in the MCP or upstream API.
- Process-backed `stdio` servers, plugin-managed servers and user-owned servers can have
  different visibility semantics; read the exact release documentation.

Source: [config-profile MCP overrides (pinned)](https://github.com/LibreChat-AI/LibreChat/blob/7b580c48848bfefd26d5777eb8cd1ca87f8ac9d9/docs/mcp-overrides.md),
[access control](https://www.librechat.ai/docs/features/access_control).

### MCP and API actions

- For remote MCP, inspect documented `mcpServers` and supported transport; use
  streamable HTTP when the target release supports it and scope outbound destinations.
- `{{LIBRECHAT_USER_ID}}` / `{{LIBRECHAT_USER_ROLE}}` can be contextual template
  values in supported settings, **not an authorization token** on their own.
  The MCP service must trust a validated delegated identity or authenticated gateway.
- For HTTP Actions, inspect the separate `actions` config/network rules;
  never assume MCP network policy also governs Actions.
- A shared service credential used to connect to MCP must not authorize all
  underlying tenants unless that is an explicit, independently enforced policy.

Sources: [MCP configuration](https://www.librechat.ai/docs/configuration/librechat_yaml/object_structure/mcp_servers),
[MCP network settings](https://www.librechat.ai/docs/configuration/librechat_yaml/object_structure/mcp_settings),
[Actions](https://www.librechat.ai/docs/configuration/librechat_yaml/object_structure/actions).

### SDK runtimes and workflows

- Built-in agents, subagents/handoffs and external workflows are different levels of control.
  For mandatory approvals and loops, treat the workflow owner's state machine as authoritative.
- The pinned LibreChat SDK runtime contract allows operator-installed `sdkRuntimes`.
  A local trusted module exports `protocolVersion: 1` and
  `createRun({ config, identity })` returning a real SDK `Run`.
  It must preserve host handlers, hooks, identity, checkpointing and cancellation.
- Binding a saved agent to a runtime is **experimental / version-gated**.
  Remote workers require an independently authorized identity and compatible
  transport; loss of a stream does not undo tool effects.
- A local runtime module executes with the host's privileges, not in a sandbox.
  Test unknown runtime, unauthorized role, stop, persistence and approval resume.

Sources: [runtime integration contract (pinned)](https://github.com/LibreChat-AI/LibreChat/blob/7b580c48848bfefd26d5777eb8cd1ca87f8ac9d9/docs/sdk/agents.md),
[@librechat/agents (pinned)](https://github.com/LibreChat-AI/agents/blob/502095dd54b40681a6fd132fa0a6382da487fe5e/README.md).

### RAG, skills and evaluation

- LibreChat File Search / agent file knowledge is not a built-in universal "Knowledge MCP".
  Automatic indexing of every chat or every MCP response is a **separate development task**.
- A general user/group/tenant knowledge base must add authenticated retrieval filters
  and source-level ACL propagation; vector similarity is not an authorization decision.
- For Skills, use the installed host's supported import/deployment/sync mechanism;
  packaging a `SKILL.md` does not grant tool permissions.
- Test real tool selection and independent backend effects, not only whether a
  sample prompt produced plausible text.

Sources: [RAG API](https://www.librechat.ai/docs/configuration/rag_api),
[Skills](https://www.librechat.ai/docs/features/skills),
[Agents](https://www.librechat.ai/docs/features/agents).

## Other hosts and libraries

For Open WebUI, Dify, Flowise, custom LangGraph applications, IDE agents or an in-house
SDK host, map the same trust boundaries and lifecycle to their **actual installed APIs**.
Some hosts have no MCP discovery, no native HITL, no per-user vector ACL, no
saved-agent runtime binding or no supported plugin hot reload. Say "not supported"
and use a small external adapter instead of inventing platform settings.

## Evidence requirement

Distinguish: documented capability, pinned source inspection, static config validation,
executed integration smoke and evaluated production behavior. Do not claim the latter
from a skill file or documentation alone.
