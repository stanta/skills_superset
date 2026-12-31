# Skill Superset: Meta-Skill Discovery

**In the `metaskills` branch, ordinary skill discovery exposes only meta-skills.** Each is an ordinary Agent Skill with standard `SKILL.md`, `name` and `description`. No agent-time scripts, MCP server, embedding API, or special loader is needed.

## How a simple agent navigates

**Path base is the containing file.** This root README correctly uses `atomic-skills/`. From any `skills/meta-*/SKILL.md`, use `../../atomic-skills/`; from its `references/members.md` (or the specialist `references/legacy-names.md`), use `../../../atomic-skills/`. Search/open each file relative to its own directory, even if the agent's initial skill search is restricted to `skills/`.

1. Search only `skills/` and read a relevant `skills/meta-*/SKILL.md`.
2. Decompose the request and search/read that meta-skill's static `references/members.md`.
3. Read the selected `atomic-skills/<original-id>/SKILL.md` with normal file reading. Repeat for distinct subtasks; do not bulk-load atomic skills.

**Get full skill details with ordinary file-search tools.** A meta-skill's `references/members.md` is an index, not the instructions. **Use the existing file-search tool on the exact path** given for the chosen child (for example, `atomic-skills/react-expert/SKILL.md`), then open/read the entire matching file. If exact-file filtering is unavailable, search the parent directory of that path for `SKILL.md` and open the exact match; an existing direct file-read tool also works. If the chosen `SKILL.md` points to `references/` or other documentation, search/read only those files under the chosen child's directory. Do not substitute a search snippet or catalog summary for the full skill body, and do not run scripts or MCP for skill discovery. Repeat this file-search step for each additional subtask; broad first-level discovery remains restricted to `skills/`.


For a request naming a particular original skill, use [the exact-name registry](skills/meta-specialist-catalog/references/legacy-names.md), or read the known `atomic-skills/<original-id>/SKILL.md` directly. The registry contains all original skills and exact paths.

**Configure initial skill discovery to scan `skills/`, not the repository root.** A repository-global `**/SKILL.md` search also sees atomic files; visibility applies to the configured skill root, not unrestricted code search.

## First-level meta-skills

- [`meta-agent-systems`](skills/meta-agent-systems/SKILL.md) — LLM agents, routing, memory and context.
- [`meta-software-architecture`](skills/meta-software-architecture/SKILL.md) — software architecture, code and refactoring.
- [`meta-frontend-web`](skills/meta-frontend-web/SKILL.md) — React, Vue, Angular and web UI.
- [`meta-backend-services`](skills/meta-backend-services/SKILL.md) — backend APIs, data stores and services.
- [`meta-mobile-desktop`](skills/meta-mobile-desktop/SKILL.md) — iOS, Android, Flutter and desktop apps.
- [`meta-devops-cloud`](skills/meta-devops-cloud/SKILL.md) — CI/CD, cloud deployment and observability.
- [`meta-security-compliance`](skills/meta-security-compliance/SKILL.md) — security, authorization and compliance.
- [`meta-testing-quality`](skills/meta-testing-quality/SKILL.md) — testing, QA, agent evals and debugging.
- [`meta-data-analytics`](skills/meta-data-analytics/SKILL.md) — data analytics, SQL and dashboards.
- [`meta-machine-learning`](skills/meta-machine-learning/SKILL.md) — machine learning and embeddings.
- [`meta-genomics-omics`](skills/meta-genomics-omics/SKILL.md) — genomics, NGS and transcriptomics.
- [`meta-molecular-discovery`](skills/meta-molecular-discovery/SKILL.md) — protein structures and molecular design.
- [`meta-clinical-health`](skills/meta-clinical-health/SKILL.md) — clinical and medical research.
- [`meta-research-knowledge`](skills/meta-research-knowledge/SKILL.md) — literature, citations and evidence synthesis.
- [`meta-visual-design`](skills/meta-visual-design/SKILL.md) — Figma, UX, images and accessibility.
- [`meta-media-production`](skills/meta-media-production/SKILL.md) — video, audio, writing and media creation.
- [`meta-narrative-worldbuilding`](skills/meta-narrative-worldbuilding/SKILL.md) — fictional universes, worldbuilding, canon, chronology, character systems, serialized arcs and lore continuity.
- [`meta-marketing-growth`](skills/meta-marketing-growth/SKILL.md) — SEO, marketing and growth.
- [`meta-product-business`](skills/meta-product-business/SKILL.md) — product management, specifications and operations.
- [`meta-finance-payments`](skills/meta-finance-payments/SKILL.md) — payments, budgeting and finance.
- [`meta-office-documents`](skills/meta-office-documents/SKILL.md) — PDF, Word, spreadsheets and slides.
- [`meta-workplace-integrations`](skills/meta-workplace-integrations/SKILL.md) — Google, Slack, Notion and workplace apps.
- [`meta-customer-communications`](skills/meta-customer-communications/SKILL.md) — Twilio, Zoom, voice, email and messaging.
- [`meta-commerce-platforms`](skills/meta-commerce-platforms/SKILL.md) — Shopify, ecommerce and checkout.
- [`meta-browser-automation`](skills/meta-browser-automation/SKILL.md) — browser navigation, testing and scraping.
- [`meta-web3-blockchain`](skills/meta-web3-blockchain/SKILL.md) — blockchain nodes and validators, TON, smart contracts, Ethereum EIP/ERC standards and Web3.
- [`meta-specialist-catalog`](skills/meta-specialist-catalog/SKILL.md) — rare domains and exact lookup of an original skill.

## TON smart contract development

Use [ton-smart-contract-developer](atomic-skills/ton-smart-contract-developer/SKILL.md) for Tolk/Acton, TVM, TL-B, Jettons/NFTs, async settlement, legacy FunC/Tact maintenance, security and release gates. Discover it through `meta-web3-blockchain` or `meta-security-compliance`. Read only the relevant architecture, security, release and source references. The existing `ton-smart-contracts-specialist` remains available for legacy project-specific guidance and exact-name lookup. No new first-level meta-skill or runtime loader is required.

## Ethereum standards authoring

[ethereum-eip-erc](atomic-skills/ethereum-eip-erc/SKILL.md) is a project-neutral workflow for researching, drafting, reviewing and preparing EIPs and ERCs. Discover it through `meta-web3-blockchain` or `meta-software-architecture`, then load only the needed references. It covers EIP-1, prior art, minimal normative interfaces, security, conformance, discussion and current upstream validation. It does not replace implementation skills or grant permission to publish.

## Portable AI application and agent-host skills

14 cross-project skills derived from an earlier 19-skill LibreChat-focused kit. They cover deployment, models, MCP/OpenAPI, identity and tool ACL, SDK modules, human-approved workflows, RAG, sandboxing and operations **without depending on one chat host**. Existing skills such as `agent-mcp-integration`, `mcp-developer`, `rag-optimizer`, `agent-evals-lab`, `agent-skill-development` and `llm-observability-ops` are reused for overlapping work. Select 1–3 relevant children via the first-level meta catalog; do not bulk-load the family.

| Atomic skill | Use |
| --- | --- |
| [`ai-platform-backup-recovery`](atomic-skills/ai-platform-backup-recovery/SKILL.md) | Multi-store backup and verified restore. |
| [`ai-platform-capacity-cost`](atomic-skills/ai-platform-capacity-cost/SKILL.md) | AI workload latency, quotas, cost and scaling. |
| [`ai-platform-deployment-config`](atomic-skills/ai-platform-deployment-config/SKILL.md) | Self-hosted AI app deployment and effective config. |
| [`ai-platform-identity-acl`](atomic-skills/ai-platform-identity-acl/SKILL.md) | SSO, roles, agents, tools and tenant data access. |
| [`ai-platform-release-migration`](atomic-skills/ai-platform-release-migration/SKILL.md) | Compatible upgrades and rollback. |
| [`agent-integration-security-review`](atomic-skills/agent-integration-security-review/SKILL.md) | Prompt injection, SSRF, delegated credentials and isolation tests. |
| [`agent-openapi-tools`](atomic-skills/agent-openapi-tools/SKILL.md) | REST/OpenAPI integrations as bounded agent tools. |
| [`agent-sandbox-multimodal`](atomic-skills/agent-sandbox-multimodal/SKILL.md) | Isolated code execution, media and artifact workflows. |
| [`agent-sdk-runtime-boundary`](atomic-skills/agent-sdk-runtime-boundary/SKILL.md) | Extending host SDK runtimes and remote workers. |
| [`agent-service-api-integration`](atomic-skills/agent-service-api-integration/SKILL.md) | Invoke agents via API, events, jobs and schedules. |
| [`agent-workflow-approval-state`](atomic-skills/agent-workflow-approval-state/SKILL.md) | Conditional state machines, HITL, retries and resume. |
| [`llm-provider-compatibility-gate`](atomic-skills/llm-provider-compatibility-gate/SKILL.md) | Streaming, tool calling, model gateway capability checks. |
| [`mcp-tool-authorization`](atomic-skills/mcp-tool-authorization/SKILL.md) | Per-user MCP discovery, invocation and record access. |
| [`rag-content-access-lifecycle`](atomic-skills/rag-content-access-lifecycle/SKILL.md) | User-scoped RAG, indexing, citations and deletion. |

See the [original-to-portable mapping](docs/guides/portable-agent-platform-skills.md) and [host adapters, including LibreChat](docs/guides/agent-platform-adapters.md). Host-specific configuration is **not** assumed to exist on other platforms.

## DSPy-derived AI engineering skills

Twelve portable skills for typed LLM contracts, evaluation, prompt/demo optimization, bounded refinement, RLM research, RAG/tool use, staged reasoning, cost comparisons, architecture experiments and independent regression gating. Start at [the guide](docs/guides/dspy-agent-skills.md) or choose a relevant meta-skill; direct lookup remains available in the [exact-name registry](skills/meta-specialist-catalog/references/legacy-names.md).

- [`task-contract-designer`](atomic-skills/task-contract-designer/SKILL.md) — Convert ambiguous LLM work into typed inputs, outputs, invariants and measurable evidence requirements using DSPy signatures.
- [`llm-eval-engineer`](atomic-skills/llm-eval-engineer/SKILL.md) — Build reproducible LLM and agent evaluations with leakage-resistant datasets, slices, metrics and confidence-aware reporting.
- [`prompt-optimizer`](atomic-skills/prompt-optimizer/SKILL.md) — Optimize a measured LLM task's instructions and demonstrations offline with GEPA or MIPROv2.
- [`few-shot-learning`](atomic-skills/few-shot-learning/SKILL.md) — Choose and validate demonstrations with LabeledFewShot and BootstrapFewShot without changing model weights.
- [`self-refinement`](atomic-skills/self-refinement/SKILL.md) — Use bounded candidate search and feedback-based correction (BestOfN, Refine) for verifiable outputs.
- [`long-context-research`](atomic-skills/long-context-research/SKILL.md) — Research large document corpora with RLM-style programmatic exploration, bounded subcalls and source-located synthesis.
- [`rag-optimizer`](atomic-skills/rag-optimizer/SKILL.md) — Improve retrieval-augmented generation with separate retrieval, grounding, answer-quality and efficiency metrics.
- [`tool-use-optimizer`](atomic-skills/tool-use-optimizer/SKILL.md) — Evaluate agent tool selection, argument construction and bounded recovery with ReAct or approved MCP adapters.
- [`multi-step-reasoning`](atomic-skills/multi-step-reasoning/SKILL.md) — Build a small typed multi-stage DSPy program with verifiable intermediate artifacts.
- [`model-cost-optimizer`](atomic-skills/model-cost-optimizer/SKILL.md) — Choose model routing and optimizer configurations that meet measured quality/safety floors at lower complete lifecycle cost.
- [`agent-architecture-evolver`](atomic-skills/agent-architecture-evolver/SKILL.md) — Experiment with program structure using DSPy Flex/GEPA under isolated code execution and independent review.
- [`ai-regression-gate`](atomic-skills/ai-regression-gate/SKILL.md) — Deterministically check quality, safety, provenance, cost and latency before independent release authorization.

These are original DSPy-informed workflows, not official DSPy skills or measured performance claims.

## Software simplicity and code debloating

For Lean/KISS/YAGNI, AHA, overengineering, architecture/code bloat, «оверинжиниринг» or «раздувание кода», start with [meta-software-architecture](skills/meta-software-architecture/SKILL.md). Select the atomic skill by the required result; load 1–3 children for the current subtask.

| Required result | Atomic skill |
| --- | --- |
| Choose the smallest architecture that meets current requirements | [design-minimal-architecture](atomic-skills/design-minimal-architecture/SKILL.md) |
| Simplify existing abstractions and module boundaries while preserving behavior | [simplify-code-structure](atomic-skills/simplify-code-structure/SKILL.md) |
| Remove obsolete code, feature flags and dependencies with consumer evidence | [remove-obsolete-code](atomic-skills/remove-obsolete-code/SKILL.md) |
| Independently review a diff for unnecessary complexity and scope growth | [review-change-complexity](atomic-skills/review-change-complexity/SKILL.md) |

Backend design/refactoring, DevOps cleanup and QA review also route through their existing meta-skills. [meta-agent-systems](skills/meta-agent-systems/SKILL.md) provides a cross-domain route for AI-generated and multiagent code bloat. These are focused execution workflows alongside the existing general architecture and code-review skills.

## Narrative worldbuilding and continuity

For fictional universes, story/show bibles, canon governance, timelines, recurring character systems, long-running arcs, retcons and contradiction checks, use [meta-narrative-worldbuilding](skills/meta-narrative-worldbuilding/SKILL.md). It routes to eight focused atomic skills and separates narrative-system work from visual/media production. Research grounding and failure cases are summarized in [worldbuilding-canon-continuity-practices](docs/research/worldbuilding-canon-continuity-practices.md).

For fairy-tale creation, Propp morphology, structural analysis, story repair and modern adaptations, use [Волшебный сказочник / magical-storyteller](atomic-skills/magical-storyteller/SKILL.md). It combines narrative morphology, character choices and an independent attention layer; `catch-attention` is optional. The skill also belongs to [meta-media-production](skills/meta-media-production/SKILL.md).

## ChatGPT history exports and personal knowledge bases

For privacy-first processing of ChatGPT account data-export ZIPs, numbered `conversations.json` shards, edited/regenerated message branches, media pointers, Markdown/JSONL conversion, and provenance-aware RAG, use [chatgpt-export-knowledge-engineering](atomic-skills/chatgpt-export-knowledge-engineering/SKILL.md). It ships a dependency-free local Python converter, synthetic tests, data-loss and privacy guards, and operational references. Discover it through `meta-agent-systems` or `meta-data-analytics`.
## AI-agent answer data quality

For high-stakes factual, numeric or source-grounded agent output, use [ai-agent-response-data-quality](atomic-skills/ai-agent-response-data-quality/SKILL.md). It verifies atomic claims, source provenance and revisions, deterministic calculations, completeness and freshness; missing user inputs become resumable clarification requests rather than guesses. The skill is discoverable through `meta-agent-systems` and `meta-testing-quality`; its `references/` contain the operational playbook, evaluation contract and researched sources.

## Grammar-based graph compression

For repeated-subgraph compression, graph grammars, gRePair/SL-HR, SUBDUE/MDL discovery, queryable compressed graphs, and approximate graph-symbol dictionaries, use [grammar-based-graph-compression](atomic-skills/grammar-based-graph-compression/SKILL.md). It is discoverable through `meta-data-analytics` and `meta-research-knowledge`; its references separate exact lossless grammar compression from graph grammar induction/generation and connect safely to the existing Wishart graph-compression workflow.

## Git and GitHub: task routing

For everyday Git changes, read [git-core-workflows](atomic-skills/git-core-workflows/SKILL.md); for safe undo, reflog recovery and history incidents, read [git-history-recovery](atomic-skills/git-history-recovery/SKILL.md). GitHub contributions, PR reviews, CODEOWNERS and branch protection belong to [github-pull-request-workflows](atomic-skills/github-pull-request-workflows/SKILL.md); GitHub Actions, runner trust and release security belong to [github-actions-devsecops](atomic-skills/github-actions-devsecops/SKILL.md). These atomic skills are discoverable through `meta-devops-cloud`, `meta-software-architecture` and, for Actions security, `meta-security-compliance`. See the [Russian-language practical guide](docs/guides/git-github-best-practices.md) for a human checklist and command examples.

## Apple Pay integration

For provider-neutral Apple Pay web/native setup, eligibility, merchant validation, recurring payments, payment recovery and checkout optimization, use [apple-pay-integration](atomic-skills/apple-pay-integration/SKILL.md). It is discoverable through [meta-finance-payments](skills/meta-finance-payments/SKILL.md) and [meta-mobile-desktop](skills/meta-mobile-desktop/SKILL.md). The skill includes focused references, optional provider adapters, a plan/configuration template and evaluation cases without project-specific assumptions. See the [Russian-language research guide](docs/research/apple-pay-integration-practices.md).

## Google Play publishing

For Android app/game release readiness, Play Console onboarding, signing, current policy gates, testing, review, CI and store optimization, use [google-play-publishing](atomic-skills/google-play-publishing/SKILL.md). It is framework- and project-neutral and is discoverable through `meta-mobile-desktop` and `meta-devops-cloud`. Health, AI, children, billing and restricted permissions are conditional modules, not assumptions about the product. See the [Russian practical guide](docs/guides/google-play-publishing.md) and the skill's dated source ledger; recheck volatile rules before submission.

## Compatibility and maintenance

All original atomic skill bodies and bundled resources are preserved under `atomic-skills/`; their internal relative references remain valid. Old hardcoded `skills/<original-id>/...` file paths become `atomic-skills/<original-id>/...`. Preserving old paths while hiding them from directory scanners is not possible.

---

## Who This Repository Is For

This repository is most useful for:

- AI workflow designers;
- technical leads defining structured delivery processes;
- teams using KiloCode custom modes and skills;
- engineers who want a documented path from requirements to implementation;
- technical writers and architects documenting delivery standards.

---

## How the Workflow Is Organized

The repository follows a staged model of work.

A simplified flow looks like this:

1. Business need is described.
2. An epic may be created for large initiatives.
3. A feature specification is written.
4. A summary technical plan is produced.
5. Development and test plans are created per task.
6. Code is implemented.
7. Tests are implemented.
8. Technical documentation is written.
9. Architecture documentation is updated.

The conceptual overview is documented in [workflows/.ai/full-project.md](workflows/.ai/full-project.md), while practical examples are collected in [workflows/.ai/examples/README.md](workflows/.ai/examples/README.md).

---

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── .kilocodemodes
├── package.json
├── bun.lock
├── docs/
│   ├── research/
│   └── reviews/
├── skills/
└── workflows/
    ├── fullproject.md
    └── .ai/
        ├── CustomModes.yaml
        ├── full-project.md
        ├── plan.md
        ├── agents/
        ├── commands/
        ├── examples/
        └── rules/
```

### Directory summary

| Path             | Purpose                                                                       |
| ---------------- | ----------------------------------------------------------------------------- |
| `docs/`          | Research reports and review documents that inform standards and improvements. |
| `skills/`        | Reusable skill definitions for specialized agent behavior.                    |
| `workflows/`     | Core workflow documentation, command guides, templates, and examples.         |
| `.kilocodemodes` | Custom mode definitions used by the agent system.                             |
| `package.json`   | Minimal Node package manifest used for KiloCode plugin dependency management. |

---

## Main Entry Points

If you are new to the repository, start with these files in order:

1. [README.md](README.md) — repository overview and navigation.
2. [workflows/.ai/full-project.md](workflows/.ai/full-project.md) — full workflow concept.
3. [workflows/.ai/examples/README.md](workflows/.ai/examples/README.md) — practical navigation for examples.
4. [workflows/.ai/examples/QuickStartGuide.md](workflows/.ai/examples/QuickStartGuide.md) — step-by-step walkthrough.
5. [.kilocodemodes](.kilocodemodes) — mode catalog mapped to workflow stages.

---

## Workflow Stages

The repository defines the following main stages.

| Stage                         | Goal                                                        | Primary references                                                                         |
| ----------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 0. Epic planning              | Break a large initiative into stages and business outcomes. | [workflows/.ai/agents/epic-writer.md](workflows/.ai/agents/epic-writer.md)                 |
| 1. Feature specification      | Turn business intent into functional requirements.          | [workflows/.ai/agents/feature-writer.md](workflows/.ai/agents/feature-writer.md)           |
| 2. Summary technical planning | Create a high-level implementation plan for a feature.      | [workflows/.ai/agents/summary-plan-writer.md](workflows/.ai/agents/summary-plan-writer.md) |
| 3. Development planning       | Produce a task-level coding plan.                           | [workflows/.ai/agents/dev-plan-writer.md](workflows/.ai/agents/dev-plan-writer.md)         |
| 4. Test planning              | Produce a task-level testing plan.                          | [workflows/.ai/agents/test-plan-writer.md](workflows/.ai/agents/test-plan-writer.md)       |
| 5. Code implementation        | Implement planned functionality.                            | [workflows/.ai/agents/php-developer.md](workflows/.ai/agents/php-developer.md)             |
| 6. Test implementation        | Implement tests for delivered functionality.                | [workflows/.ai/agents/php-test-developer.md](workflows/.ai/agents/php-test-developer.md)   |
| 7. Technical documentation    | Write implementation-facing documentation.                  | [workflows/.ai/agents/tech-doc-writer.md](workflows/.ai/agents/tech-doc-writer.md)         |
| 8. Architecture documentation | Update system-level architecture documentation.             | [workflows/.ai/agents/arch-doc-writer.md](workflows/.ai/agents/arch-doc-writer.md)         |

The same lifecycle is reflected in the custom modes listed in [.kilocodemodes](.kilocodemodes).

---

## Key Directories in Detail

### `workflows/`

This is the core process directory.

Important files and subdirectories:

- [workflows/.ai/full-project.md](workflows/.ai/full-project.md) — conceptual description of the end-to-end process.
- [workflows/.ai/CustomModes.yaml](workflows/.ai/CustomModes.yaml) — YAML version of workflow-oriented mode definitions.
- [workflows/.ai/agents/](workflows/.ai/agents/) — role-specific instructions for each stage.
- [workflows/.ai/commands/](workflows/.ai/commands/) — command-level usage guides.
- [workflows/.ai/examples/](workflows/.ai/examples/) — onboarding material, examples, and FAQ.
- [workflows/.ai/rules/](workflows/.ai/rules/) — supporting standards and guidance.
- [workflows/.ai/agents/Template/](workflows/.ai/agents/Template/) — reusable templates for generated artifacts.

### `skills/`

This directory contains reusable specialist skills. Each skill typically includes a [SKILL.md](skills/techwriter/SKILL.md) file and, in many cases, supporting reference documents.

Examples of skill categories present in the repository include:

- architecture and technical design;
- API design;
- code review and security review;
- debugging and testing;
- frontend, backend, database, and infrastructure specialties;
- documentation and technical writing.

This directory is intended to make agent behavior more consistent, reusable, and easier to maintain.

### `docs/`

This directory contains reference documentation about quality, architecture, and process improvement.

Current visible sections:

- [docs/research/](docs/research/) — longer research reports.
- [docs/reviews/](docs/reviews/) — focused review and gap-analysis documents.

---

## Skill Navigation

The [skills/](skills/) directory contains reusable specialist capabilities. Use this section as a directory map when selecting a skill for a task or when updating skill documentation.

### Architecture, platform, and operations

| Skill                                                      | Use when you need                                                                          |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [architecture-designer](skills/architecture-designer/)     | System architecture, architecture decisions, scalability planning, or architecture review. |
| [cloud-architect](skills/cloud-architect/)                 | Cloud architecture, migration planning, disaster recovery, and cost optimization.          |
| [devops](skills/devops/)                                   | CI/CD, infrastructure automation, secure delivery, and developer workflow optimization.    |
| [devops-engineer](skills/devops-engineer/)                 | Docker, Kubernetes, Terraform, GitOps, deployment automation, and platform operations.     |
| [gitlab-cicd-devsecops](skills/gitlab-cicd-devsecops/)     | GitLab CI/CD, runner isolation, protected production, OIDC, DevSecOps scanning, GitOps, and software supply-chain controls. |
| [kubernetes-specialist](skills/kubernetes-specialist/)     | Kubernetes workloads, Helm, RBAC, NetworkPolicies, storage, and pod troubleshooting.       |
| [legacy-modernizer](skills/legacy-modernizer/)             | Incremental modernization, strangler patterns, dependency mapping, and migration planning. |
| [microservices-architect](skills/microservices-architect/) | Service decomposition, distributed systems, DDD, sagas, CQRS, and service boundaries.      |
| [monitoring-expert](skills/monitoring-expert/)             | Metrics, logs, tracing, dashboards, alerts, profiling, and capacity planning.              |
| [sentry-glitchtip-observability](skills/sentry-glitchtip-observability/) | Sentry/GlitchTip errors, tracing, releases, source maps, privacy, sampling, alerts, and self-hosting. |
| [sre-engineer](skills/sre-engineer/)                       | SLOs, error budgets, incident response, toil reduction, and reliability engineering.       |
| [terraform-engineer](skills/terraform-engineer/)           | Terraform modules, state management, provider configuration, and infrastructure testing.   |
| [use-railway](skills/use-railway/)                         | Railway deployments, services, environments, variables, domains, and troubleshooting.      |

### Governance, Git, and smart-contract infrastructure

| Skill | Use when you need |
| ----- | ----------------- |
| [gitlab-development](skills/gitlab-development/) | GitLab CE/Self-Managed core or UX changes, Gitaly-safe repository integration, governed branches, MR governance widgets, GraphQL/Vue/Pajamas, and feature-flagged rollout. |
| [gosh-development](skills/gosh-development/) | GOSH smart-contract/version discipline, git-remote-gosh integration, exact Git-object verification, and separation of verifiable Git storage from external governance. |
| [alligator-development](skills/alligator-development/) | Agora/Optimism Alligator-style partial delegation, re-delegation, authority paths, ballot-scoped delegation graphs, conservation invariants, and delegation indexing. |
| [ballot-contracts](skills/ballot-contracts/) | Security-critical voting/ballot contracts, exact-Git-commit ballots, electorate snapshots, quorum/thresholds, signatures, timelocks, stale-parent protection, and CanonicalHeadRegistry execution. |

### Backend, full-stack, and API development

| Skill                                                | Use when you need                                                                                 |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| [api-designer](skills/api-designer/)                 | REST or GraphQL API design, OpenAPI specs, versioning, pagination, and error patterns.            |
| [csharp-developer](skills/csharp-developer/)         | C#, .NET, ASP.NET Core APIs, Entity Framework, Blazor, and async application patterns.            |
| [django-expert](skills/django-expert/)               | Django, Django REST Framework, models, serializers, viewsets, and ORM optimization.               |
| [dotnet-core-expert](skills/dotnet-core-expert/)     | .NET 8, Minimal APIs, clean architecture, CQRS, JWT, and cloud-native services.                   |
| [fastapi-expert](skills/fastapi-expert/)             | FastAPI, Pydantic, async Python APIs, SQLAlchemy async, JWT, and OpenAPI.                         |
| [fullstack-guardian](skills/fullstack-guardian/)     | Secure full-stack features spanning frontend, backend, database, and API layers.                  |
| [golang-pro](skills/golang-pro/)                     | Go services, goroutines, channels, gRPC, REST, benchmarks, and table-driven tests.                |
| [graphql-architect](skills/graphql-architect/)       | GraphQL schemas, resolvers, Apollo Federation, DataLoader, subscriptions, and query optimization. |
| [java-architect](skills/java-architect/)             | Enterprise Java, Spring Boot, JPA, WebFlux, Spring Security, OAuth2, and JWT.                     |
| [laravel-specialist](skills/laravel-specialist/)     | Laravel applications, Eloquent, Sanctum, Horizon, Livewire, APIs, and Pest/PHPUnit tests.         |
| [nestjs-expert](skills/nestjs-expert/)               | NestJS modules, controllers, services, DTOs, guards, interceptors, Swagger, and tests.            |
| [php-pro](skills/php-pro/)                           | Modern PHP, Laravel, Symfony, strict typing, PSR standards, PHPUnit, Pest, and APIs.              |
| [rails-expert](skills/rails-expert/)                 | Rails, Active Record, Hotwire, Turbo, Action Cable, Sidekiq, and RSpec.                           |
| [spring-boot-engineer](skills/spring-boot-engineer/) | Spring Boot, Spring Security, Spring Data JPA, WebFlux, and Java microservices.                   |
| [websocket-engineer](skills/websocket-engineer/)     | WebSocket or Socket.IO systems, real-time messaging, rooms, presence, and Redis scaling.          |

### Frontend, mobile, UI, and web platforms

| Skill                                                                  | Use when you need                                                                                      |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| [angular-architect](skills/angular-architect/)                         | Angular standalone components, routing, guards, NgRx, RxJS, signals, and tests.                        |
| [flutter-expert](skills/flutter-expert/)                               | Flutter and Dart apps, widgets, Riverpod, Bloc, GoRouter, and performance tuning.                      |
| [frontend-react-dev](skills/frontend-react-dev/)                       | Senior React or Next.js frontend guidance across architecture, TypeScript, accessibility, and testing. |
| [frontend-vue-developer](skills/frontend-vue-developer/)               | Vue 3 or Nuxt frontend architecture, reactivity, TypeScript, accessibility, and testing.               |
| [nextjs-developer](skills/nextjs-developer/)                           | Next.js App Router, server components, server actions, route handlers, middleware, and Vercel.         |
| [nextjs15-vercel-ai-sdk](skills/nextjs15-vercel-ai-sdk/)               | Next.js 15, Vercel AI SDK, streaming chat, shadcn/ui, Zustand, TanStack Query, and Tailwind.           |
| [react-expert](skills/react-expert/)                                   | React components, hooks, Suspense, server components, rendering issues, and state management.          |
| [react-native-expert](skills/react-native-expert/)                     | React Native or Expo apps, navigation, native modules, FlatList performance, and platform behavior.    |
| [shopify-expert](skills/shopify-expert/)                               | Shopify themes, Liquid, Storefront API, Hydrogen, apps, checkout extensions, and Functions.            |
| [swift-expert](skills/swift-expert/)                                   | Swift, SwiftUI, UIKit, Combine, async/await, actors, and Apple-platform apps.                          |
| [telegram-mini-apps-specialist](skills/telegram-mini-apps-specialist/) | Telegram Mini Apps, React/Vite, Telegram runtime APIs, TON Connect, and wallet flows.                  |
| [ux](skills/ux/)                                                       | UX/UI design, user flows, wireframes, design systems, prototypes, and accessibility.                   |
| [vue-expert](skills/vue-expert/)                                       | Vue 3, Composition API, Nuxt 3, Pinia, Quasar, PWA, Vite, and TypeScript.                              |
| [vue-expert-js](skills/vue-expert-js/)                                 | Vue 3 with JavaScript-only projects, JSDoc typing, Vite, routing, and state management.                |
| [web-design-guidelines](skills/web-design-guidelines/)                 | UI, UX, and accessibility reviews against web interface best practices.                                |
| [webdesigner-in-medical-area](skills/webdesigner-in-medical-area/)     | Healthcare UX/UI, patient portals, telemedicine, clinic websites, and compliance-aware design.         |
| [wordpress-pro](skills/wordpress-pro/)                                 | WordPress themes, plugins, Gutenberg blocks, WooCommerce, REST API, and performance/security.          |

### Languages, data, and domain-specific engineering

| Skill                                                                    | Use when you need                                                                               |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| [cli-developer](skills/cli-developer/)                                   | CLI tools, argument parsing, interactive prompts, progress indicators, and shell completion.    |
| [cpp-pro](skills/cpp-pro/)                                               | Modern C++, templates, CMake, concurrency, SIMD, memory management, and performance.            |
| [database-optimizer](skills/database-optimizer/)                         | PostgreSQL or MySQL query optimization, indexes, execution plans, and lock contention.          |
| [embedded-systems](skills/embedded-systems/)                             | STM32, ESP32, FreeRTOS, bare-metal firmware, interrupts, DMA, and power optimization.           |
| [game-developer](skills/game-developer/)                                 | Unity, Unreal Engine, ECS, physics, multiplayer networking, shaders, and game optimization.     |
| [google-colab-python](skills/google-colab-python/)                       | Reproducible, resource-aware Python workflows for Google Colab, Drive staging, checkpoints, GPU/RAM checks, and notebook hygiene. |
| [javascript-pro](skills/javascript-pro/)                                 | JavaScript, ES modules, async flows, Node.js APIs, browser performance, and Web Workers.        |
| [kotlin-specialist](skills/kotlin-specialist/)                           | Kotlin coroutines, Flow, multiplatform development, Compose, Ktor, and DSLs.                    |
| [mongodb-atlas-local](skills/mongodb-atlas-local/)                       | MongoDB Atlas Local, Docker setup, auth-enabled local development, and vector search bootstrap. |
| [mongodb-operator](skills/mongodb-operator/)                             | MongoDB schemas, indexes, query paths, persistence, growth, and operational safeguards.         |
| [nats-jetstream](skills/nats-jetstream/)                                 | NATS JetStream, async Python services, durable subscriptions, retries, and acknowledgments.     |
| [pandas-pro](skills/pandas-pro/)                                         | pandas DataFrame operations, cleaning, joins, aggregation, time series, and performance.        |
| [postgres-pro](skills/postgres-pro/)                                     | PostgreSQL tuning, EXPLAIN analysis, JSONB, extensions, VACUUM, and replication.                |
| [python-dev](skills/python-dev/)                                         | Senior Python backend design, refactoring, typing, validation, async safety, and testing.       |
| [python-pro](skills/python-pro/)                                         | Python 3.14, type hints, async/await, dataclasses, pytest, black, ruff, and mypy.               |
| [rust-engineer](atomic-skills/rust-engineer/)                                   | Production Rust: 2024/2021, ownership, Tokio/WebSocket, CI, safety, FFI, and performance.               |
| [salesforce-developer](skills/salesforce-developer/)                     | Apex, Lightning Web Components, SOQL, triggers, batch jobs, platform events, and Salesforce DX. |
| [spark-engineer](skills/spark-engineer/)                                 | Apache Spark jobs, DataFrames, Spark SQL, RDDs, shuffle tuning, and structured streaming.       |
| [sql-pro](skills/sql-pro/)                                               | SQL queries, joins, window functions, CTEs, indexing, EXPLAIN plans, and schema design.         |
| [sqlalchemy-alembic-expert](skills/sqlalchemy-alembic-expert/)           | SQLAlchemy and Alembic database models, migrations, sessions, and schema evolution.             |
| [ton-smart-contracts-specialist](skills/ton-smart-contracts-specialist/) | TON smart contracts, Tact, FunC, opcodes, wrappers, and app integration boundaries.             |
| [typescript-pro](skills/typescript-pro/)                                 | Advanced TypeScript types, generics, utility types, type guards, branded types, and tRPC.       |

### AI, LLM, RAG, automation, and agent tooling

| Skill                                                                      | Use when you need                                                                                     |
| -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| [agent-evals-lab](skills/agent-evals-lab/)                                 | Evaluation suites for LLM agents, RAG flows, tool-using assistants, and regression gates.             |
| [fine-tuning-expert](skills/fine-tuning-expert/)                           | LoRA, QLoRA, PEFT, model fine-tuning, datasets, hyperparameters, and deployment.                      |
| [langfuse](skills/langfuse/)                                               | Langfuse traces, prompts, datasets, scores, sessions, API access, and documentation lookup.           |
| [langfuse-add-model-price](skills/langfuse-add-model-price/)               | Langfuse model pricing updates and related operational maintenance.                                   |
| [langfuse-backend-dev-guidelines](skills/langfuse-backend-dev-guidelines/) | Langfuse backend development conventions and implementation guidance.                                 |
| [langfuse-skill-developer](skills/langfuse-skill-developer/)               | Langfuse-related skill development and maintenance.                                                   |
| [langgraph-agent-runtime](skills/langgraph-agent-runtime/)                 | LangGraph state schemas, node contracts, routing, tool loops, checkpointing, and runtime diagnosis.   |
| [long-horizon-context-management](skills/long-horizon-context-management/) | Lossless history, bounded task state, tool-result projection, retention, compaction, and rollout gates. |
| [llm-observability-ops](skills/llm-observability-ops/)                     | LLM tracing, prompt observability, tool-call diagnostics, retrieval spans, and release analysis.      |
| [mcp-builder](skills/mcp-builder/)                                         | Building high-quality MCP servers for external APIs and tool integrations.                            |
| [mcp-developer](skills/mcp-developer/)                                     | MCP servers, clients, transports, schemas, tool handlers, resources, and protocol debugging.          |
| [milvus-vector-ops](skills/milvus-vector-ops/)                             | Milvus vector database operations, hybrid search, indexing, schemas, and pymilvus services.           |
| [ml-pipeline](skills/ml-pipeline/)                                         | ML pipelines, MLflow, W&B, Kubeflow, Airflow, feature stores, model registries, and retraining.       |
| [n8n-code-javascript](skills/n8n-code-javascript/)                         | JavaScript code in n8n Code nodes, `$input`, `$json`, `$node`, helpers, and dates.                    |
| [n8n-code-python](skills/n8n-code-python/)                                 | Python code in n8n Code nodes, `_input`, `_json`, `_node`, and standard-library workflows.            |
| [n8n-expression-syntax](skills/n8n-expression-syntax/)                     | n8n expressions, `{{ }}` syntax, `$json`, `$node`, and expression troubleshooting.                    |
| [n8n-mcp-tools-expert](skills/n8n-mcp-tools-expert/)                       | n8n MCP tools, node search, configuration validation, templates, and workflow management.             |
| [n8n-node-configuration](skills/n8n-node-configuration/)                   | n8n node configuration, required fields, dependencies, and common node patterns.                      |
| [n8n-validation-expert](skills/n8n-validation-expert/)                     | n8n validation errors, warnings, operator structure, profiles, and validation loops.                  |
| [n8n-workflow-best-practices](skills/n8n-workflow-best-practices/)         | Reliable n8n workflow architecture, retries, error handling, lineage, scaling, and operations.        |
| [n8n-workflow-patterns](skills/n8n-workflow-patterns/)                     | n8n workflow patterns for webhooks, HTTP APIs, databases, AI agents, and scheduled tasks.             |
| [opencode-expert](skills/opencode-expert/)                                 | OpenCode configuration, agents, permissions, providers, MCP, plugins, and TUI workflows.              |
| [prompt-engineer](skills/prompt-engineer/)                                 | Prompt design, structured output schemas, evaluation rubrics, few-shot examples, and test suites.     |
| [prompt-security-redteam](skills/prompt-security-redteam/)                 | Prompt injection, data exfiltration, unsafe tool execution, RAG attacks, and memory red teaming.      |
| [rag-architect](skills/rag-architect/)                                     | RAG systems, chunking, embeddings, vector stores, hybrid search, reranking, and retrieval evaluation. |
| [telegram-ai-bot-runtime](skills/telegram-ai-bot-runtime/)                 | Telegram bots, async handlers, AI inference, media inputs, payments, queues, and user concurrency.    |
| [tester-ai](skills/tester-ai/)                                             | Testing AI apps, chatbots, RAG systems, tool-using agents, red teaming, and eval governance.          |

### Quality, security, review, and testing

| Skill                                                                                | Use when you need                                                                                   |
| ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| [chaos-engineer](skills/chaos-engineer/)                                             | Chaos experiments, failure injection, blast-radius control, game days, and resilience testing.      |
| [code-review](skills/code-review/)                                                   | Comprehensive code reviews against requirements, quality, security, and maintainability standards.  |
| [code-reviewer](skills/code-reviewer/)                                               | Structured PR or code quality review with prioritized findings and actionable recommendations.      |
| [debugging-wizard](skills/debugging-wizard/)                                         | Systematic debugging, stack traces, logs, root-cause analysis, and hypothesis-driven fixes.         |
| [detect-architecture-antipatterns](skills/detect-architecture-antipatterns/)         | Architecture anti-pattern audits and remediation guidance.                                          |
| [detect-code-development-antipatterns](skills/detect-code-development-antipatterns/) | Code-level anti-pattern audits across frontend, backend, databases, testing, and DevOps.            |
| [playwright-expert](skills/playwright-expert/)                                       | Playwright E2E tests, fixtures, page objects, reporters, CI, mocking, and visual testing.           |
| [playwright-skill](skills/playwright-skill/)                                         | Browser automation, web app testing, screenshots, forms, responsive checks, and UX validation.      |
| [secure-code-guardian](skills/secure-code-guardian/)                                 | Authentication, authorization, input validation, encryption, OWASP prevention, and secure sessions. |
| [security](skills/security/)                                                         | Security architecture, threat modeling, compliance, infrastructure security, and incident planning. |
| [security-reviewer](skills/security-reviewer/)                                       | Security audits, vulnerability reports, dependency checks, secrets scanning, SAST, and remediation. |
| [skill-security-auditor](atomic-skills/skill-security-auditor/)                             | Admission review for agent skills: malware, prompt injection, harness violations, excessive agency, and supply-chain risk. |
| [test-master](skills/test-master/)                                                   | Unit, integration, E2E, regression, performance, security testing, coverage, and test strategy.     |
| [webapp-testing](skills/webapp-testing/)                                             | Local web application testing with Playwright, screenshots, browser logs, and UI validation.        |

### Documentation, research, education, product, and marketing

| Skill                                                                      | Use when you need                                                                                |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [ai-seo](skills/ai-seo/)                                                   | AI search visibility, AI Overviews, Perplexity citations, generative search, and LLM visibility. |
| [code-documenter](skills/code-documenter/)                                 | Docstrings, OpenAPI/Swagger, JSDoc, documentation sites, tutorials, and user guides.             |
| [competitive-ads-extractor](skills/competitive-ads-extractor/)             | Competitor ad extraction and analysis from ad libraries.                                         |
| [content-research-writer](skills/content-research-writer/)                 | Research-backed content, outlines, citations, hooks, and section-level writing support.          |
| [digital-advertizer](skills/digital-advertizer/)                           | Google Ads, Yandex Direct, AdSense, campaign structure, keywords, creatives, and tracking plans. |
| [feature-forge](skills/feature-forge/)                                     | Feature specs, requirements workshops, user stories, EARS requirements, and acceptance criteria. |
| [geo-marketologist](skills/geo-marketologist/)                             | Generative engine optimization strategy for AI search visibility and citations.                  |
| [humanizer](skills/humanizer/)                                             | Editing AI-generated writing to sound more natural and human-written.                            |
| [lead-research-assistant](skills/lead-research-assistant/)                 | Lead research, target company discovery, and contact strategy.                                   |
| [marketing-superradar](skills/marketing-superradar/)                     | Market discovery across 13 signal radars, adversarial competitor checks, TAM/SAM/SOM, SAMconc, and low-cost entry vectors. |
| [lecture-materials-improver](skills/lecture-materials-improver/)           | Improving existing teaching materials for clarity, pacing, engagement, and teachability.         |
| [lecture-pack-generator](skills/lecture-pack-generator/)                   | Complete teachable session packages, slide outlines, activities, checks, and handouts.           |
| [medical-marketologist](skills/medical-marketologist/)                     | Compliant medical marketing strategy, patient journeys, trust UX, CRO, and ads-safe messaging.   |
| [practice-materials-generator](skills/practice-materials-generator/)       | Quizzes, problems, concept checks, mini-cases, practice materials, and answer keys.              |
| [product-owner](skills/product-owner/)                                     | Product strategy, backlog management, prioritization, user stories, roadmaps, and OKRs.          |
| [sci-editor](skills/sci-editor/)                                           | Academic manuscript editing for clarity, logic, hedging, structure, and publication readiness.   |
| [sci-literature-reviewer](skills/sci-literature-reviewer/)                 | Doctoral-style literature reviews from provided sources with non-hallucinated citations.         |
| [sci-writer](skills/sci-writer/)                                           | Research manuscript drafting, IMRaD structure, gap framing, contribution framing, and hedging.   |
| [semester-module-planner](skills/semester-module-planner/)                 | Multi-week modules, syllabi, learning arcs, activities, homework, and assessment checkpoints.    |
| [skill-creator](skills/skill-creator/)                                     | Creating or updating skills with specialized knowledge, workflows, or tool integrations.         |
| [slide-writer-teaching](skills/slide-writer-teaching/)                     | Production-ready slide text, presenter notes, timing guidance, and visual suggestions.           |
| [spec-miner](skills/spec-miner/)                                           | Reverse engineering legacy or undocumented codebases into specs and architecture documentation.  |
| [technical](skills/technical/)                                             | Technical architecture guidance for full-stack applications and implementation decisions.        |
| [techwriter](skills/techwriter/)                                           | Technical documentation, guides, API references, tutorials, release notes, and changelogs.       |
| [the-fool](skills/the-fool/)                                               | Devil's advocate reviews, pre-mortems, red-team critiques, and assumption audits.                |
| [vercel-deploy](skills/vercel-deploy/)                                     | Deploying applications and websites to Vercel.                                                   |
| [vercel-react-best-practices](skills/vercel-react-best-practices/)         | React and Next.js performance best practices from Vercel Engineering.                            |
| [working-lecture-notes-generator](skills/working-lecture-notes-generator/) | Teacher-facing lecture scripts, speaking flow, board plans, timing, and fallback options.        |

---

## Research and Review Documents

The repository already includes several substantial knowledge documents.

### Research

- [docs/research/software-architecture-antipatterns-report.md](docs/research/software-architecture-antipatterns-report.md) — a detailed report on architecture anti-patterns, their causes, and refactoring strategies.
- [docs/research/code-level-antipatterns-report.md](docs/research/code-level-antipatterns-report.md) — a broad survey of code-level anti-patterns across frontend, backend, databases, testing, and DevOps.

### Reviews

- [docs/reviews/test-master-sdd-gap-analysis.md](docs/reviews/test-master-sdd-gap-analysis.md) — a review of the `test-master` skill against a spec-driven development testing approach.

These documents are useful as supporting material when evolving skills, rules, and workflow standards.

---

## Configuration Files

### [.kilocodemodes](.kilocodemodes)

Defines custom modes such as:

- epic planning;
- feature specification;
- development planning;
- test planning;
- implementation;
- testing;
- technical documentation;
- architecture documentation;
- markdown linting and fix workflows.

This file is the main registry for how the agent environment exposes workflow-specific operating modes.

### [package.json](package.json)

The repository currently has a minimal package manifest and depends on [`@kilocode/plugin`](package.json).

This indicates that the repository is centered on KiloCode-based workflow tooling rather than a traditional application runtime.

### [bun.lock](bun.lock)

Lockfile for the package manager state.

---

## Getting Started

### 1. Read the conceptual overview

Start with [workflows/.ai/full-project.md](workflows/.ai/full-project.md) to understand the intended lifecycle.

### 2. Review the quick-start materials

Use the following onboarding files:

- [workflows/.ai/examples/QuickStartGuide.md](workflows/.ai/examples/QuickStartGuide.md)
- [workflows/.ai/examples/QuickStartChecklist.md](workflows/.ai/examples/QuickStartChecklist.md)
- [workflows/.ai/examples/FAQ.md](workflows/.ai/examples/FAQ.md)

### 3. Choose the right workflow path

Use:

- epic-first flow for large, multi-stage initiatives;
- direct feature flow for smaller, self-contained work.

### 4. Use the matching mode or command per stage

Mode definitions are listed in [.kilocodemodes](.kilocodemodes), and command guides live in [workflows/.ai/commands/](workflows/.ai/commands/).

---

## Typical Usage Paths

### Path A: Large initiative

Use this path when work must be split into stages.

1. Create the epic.
2. Create a feature spec for a stage.
3. Create the summary technical plan.
4. Create development and test plans for each task.
5. Implement code and tests.
6. Write technical and architecture documentation.

Primary references:

- [workflows/.ai/commands/ra-create-epic.md](workflows/.ai/commands/ra-create-epic.md)
- [workflows/.ai/commands/ra-create-feature.md](workflows/.ai/commands/ra-create-feature.md)
- [workflows/.ai/commands/ra-create-summary-plan.md](workflows/.ai/commands/ra-create-summary-plan.md)
- [workflows/.ai/commands/ra-create-dev-plan.md](workflows/.ai/commands/ra-create-dev-plan.md)
- [workflows/.ai/commands/ra-create-test-plan.md](workflows/.ai/commands/ra-create-test-plan.md)
- [workflows/.ai/commands/ra-php-implementation.md](workflows/.ai/commands/ra-php-implementation.md)
- [workflows/.ai/commands/ra-php-test-implementation.md](workflows/.ai/commands/ra-php-test-implementation.md)
- [workflows/.ai/commands/ra-create-tech-doc.md](workflows/.ai/commands/ra-create-tech-doc.md)
- [workflows/.ai/commands/ra-create-arch-doc.md](workflows/.ai/commands/ra-create-arch-doc.md)

### Path B: Small feature

Use this path when the work does not need epic decomposition.

1. Create the feature spec directly.
2. Create the summary technical plan.
3. Continue with task plans, implementation, testing, and documentation.

A practical example of both paths is documented in [workflows/.ai/examples/QuickStartGuide.md](workflows/.ai/examples/QuickStartGuide.md).

---

## Notes and Conventions

- Most repository guidance is written in Russian, even though many skill names and technical terms remain in English.
- The repository is documentation-heavy by design; many important behaviors are encoded in Markdown instructions rather than executable application code.
- The visible dependency footprint is intentionally small because the main value of the repository is process definition, agent instruction, and reusable documentation assets.
- Large local data directories such as `lancedb/` may appear in the workspace, but they are not part of the primary onboarding path for understanding the repository structure.

---

## Recommended Reading Order

For a complete orientation, read these files in sequence:

1. [README.md](README.md)
2. [workflows/.ai/full-project.md](workflows/.ai/full-project.md)
3. [workflows/.ai/examples/README.md](workflows/.ai/examples/README.md)
4. [workflows/.ai/examples/QuickStartGuide.md](workflows/.ai/examples/QuickStartGuide.md)
5. [.kilocodemodes](.kilocodemodes)
6. [docs/research/software-architecture-antipatterns-report.md](docs/research/software-architecture-antipatterns-report.md)
7. [docs/research/code-level-antipatterns-report.md](docs/research/code-level-antipatterns-report.md)

This sequence provides context first, usage second, and deeper quality guidance last.

## Apple App Store publishing

For App Store publication (including AppleStore queries), TestFlight, review readiness, signing/privacy/payment gates, release operations and ASO, use [apple-app-store-publishing](atomic-skills/apple-app-store-publishing/SKILL.md). It is project- and framework-neutral, with reusable agent/reviewer templates, a dated primary-source ledger and evaluation cases. Discover it through [meta-mobile-desktop](skills/meta-mobile-desktop/SKILL.md) or [meta-devops-cloud](skills/meta-devops-cloud/SKILL.md); security and marketing meta-skills provide cross-domain routes.
