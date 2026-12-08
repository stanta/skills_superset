# Generalizing the LibreChat agent kit into reusable skills

Source: 19 LibreChat-specific skills assembled 2026-12-08. The new family keeps
portable **process/acceptance rules** in `atomic-skills/` and host-specific
syntax in [the adapter guide](agent-platform-adapters.md). Duplicate subject
areas already covered by mature atomic skills are reused rather than copied.

| Original LibreChat skill | Portable destination | Decision |
| --- | --- | --- |
| `librechat-deploy-config` | [ai-platform-deployment-config](../../atomic-skills/ai-platform-deployment-config/SKILL.md) | generalized |
| `librechat-backup-recovery` | [ai-platform-backup-recovery](../../atomic-skills/ai-platform-backup-recovery/SKILL.md) | generalized |
| `librechat-release-upgrade` | [ai-platform-release-migration](../../atomic-skills/ai-platform-release-migration/SKILL.md) | generalized |
| `librechat-identity-access` | [ai-platform-identity-acl](../../atomic-skills/ai-platform-identity-acl/SKILL.md) | generalized |
| `librechat-model-provider` | [llm-provider-compatibility-gate](../../atomic-skills/llm-provider-compatibility-gate/SKILL.md) | generalized |
| `librechat-actions-openapi` | [agent-openapi-tools](../../atomic-skills/agent-openapi-tools/SKILL.md) | generalized |
| `librechat-mcp-connect` | [agent-mcp-integration](../../atomic-skills/agent-mcp-integration/SKILL.md), [mcp-tool-authorization](../../atomic-skills/mcp-tool-authorization/SKILL.md) | reuse + scoped authorization |
| `librechat-mcp-develop` | [mcp-developer](../../atomic-skills/mcp-developer/SKILL.md), [mcp-tool-authorization](../../atomic-skills/mcp-tool-authorization/SKILL.md) | reuse + scoped authorization |
| `librechat-agent-workflow` | [agent-workflow-approval-state](../../atomic-skills/agent-workflow-approval-state/SKILL.md), [langgraph-agent-runtime](../../atomic-skills/langgraph-agent-runtime/SKILL.md) | generalized |
| `librechat-sdk-runtime` | [agent-sdk-runtime-boundary](../../atomic-skills/agent-sdk-runtime-boundary/SKILL.md) | generalized |
| `librechat-remote-api` | [agent-service-api-integration](../../atomic-skills/agent-service-api-integration/SKILL.md) | generalized |
| `librechat-rag-files-memory` | [rag-content-access-lifecycle](../../atomic-skills/rag-content-access-lifecycle/SKILL.md), [rag-optimizer](../../atomic-skills/rag-optimizer/SKILL.md) | generalized |
| `librechat-sandbox-media` | [agent-sandbox-multimodal](../../atomic-skills/agent-sandbox-multimodal/SKILL.md) | generalized |
| `librechat-scale-cost` | [ai-platform-capacity-cost](../../atomic-skills/ai-platform-capacity-cost/SKILL.md), [model-cost-optimizer](../../atomic-skills/model-cost-optimizer/SKILL.md) | generalized |
| `librechat-observability-incidents` | [llm-observability-ops](../../atomic-skills/llm-observability-ops/SKILL.md), [systematic-debugging](../../atomic-skills/systematic-debugging/SKILL.md) | reuse |
| `librechat-acceptance-evals` | [agent-evals-lab](../../atomic-skills/agent-evals-lab/SKILL.md), [ai-regression-gate](../../atomic-skills/ai-regression-gate/SKILL.md) | reuse |
| `librechat-core-development` | [design-minimal-architecture](../../atomic-skills/design-minimal-architecture/SKILL.md), [agent-sdk-runtime-boundary](../../atomic-skills/agent-sdk-runtime-boundary/SKILL.md) | reuse + extension |
| `librechat-security-review` | [agent-integration-security-review](../../atomic-skills/agent-integration-security-review/SKILL.md), [threat-model](../../atomic-skills/threat-model/SKILL.md) | generalized |
| `librechat-skills-plugins` | [agent-skill-development](../../atomic-skills/agent-skill-development/SKILL.md), [agent-extension-packaging](../../atomic-skills/agent-extension-packaging/SKILL.md) | reuse |

## Routing

Search `skills/meta-*/SKILL.md` first, then its `references/members.md`
and load **only the relevant 1–3 atomic skill bodies**. The new skills have
their own entries in the exact-name registry. They do not create an extra
first-level meta-skill or require an agent-time loader.

New skills are not source-code patches to LibreChat. They **do not claim**
that LibreChat, a second host, or a full integration has been run.
Checks in an atomic skill are acceptance requirements until executed with
the specified target installation and permissions.

## Portable constraints

- Resolve existing host features before proposing a new middleware/service.
- Never trust model-generated identity or approval, and check ACL at execution.
- Preserve host-owned checkpoints, streaming, cancellation and usage.
- Keep source documents and user/tenant access checks throughout RAG lifecycle.
- Bound tool loops, retries and writes; use idempotency and human approval.
- Pin external features to a documented version; keep platform syntax out of shared procedures.
