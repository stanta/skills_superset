# Source index and maintenance

Review date: 2026-12-31. Prefer official protocol documentation and accepted standards over tutorials. Resolve exact release/tag and status at implementation time; this skill intentionally avoids hard-coded tool versions.

| Source | Use |
|---|---|
| https://docs.ton.org/ | Official TON architecture, contracts, TVM, messages, fees, SDKs |
| https://docs.ton.org/onboarding/ai | Official AI agent onboarding and skills |
| https://docs.ton.org/llms.txt | Documentation discovery for agents |
| https://docs.ton.org/contracts/techniques/security | Security guidance |
| https://github.com/ton-blockchain/skills | Upstream agent skills |
| https://ton-blockchain.github.io/acton/ | Acton tooling documentation; verify installed CLI syntax |
| https://github.com/ton-blockchain/acton | Acton implementation and releases |
| https://github.com/ton-blockchain/TEPs | Canonical TEP status and specifications |
| https://github.com/ton-blockchain/ton | Node, TVM and protocol implementation |
| https://github.com/ton-org/ton-core | TypeScript cell/message codecs |
| https://github.com/ton-org/ton | TypeScript client |
| https://github.com/ton-connect | Wallet connection specifications and SDKs |
| https://github.com/ton-org/blueprint | Existing Blueprint projects |
| https://github.com/ton-org/sandbox | Existing Sandbox test suites |
| https://agentskills.io/specification | Agent skill packaging conventions |
| https://github.com/stanta/skills_superset | Project skill catalog; architecture simplicity and skill composition |

Security, testing and release gates are engineering recommendations synthesized for agent use, not claims that TON mandates every item. Check current docs before using flags, extended bounce formats, compiler syntax or verifier commands. Record source revision for any standard-dependent implementation. Third-party audit findings and tooling are supplementary; verify applicability to the specific code and language version.
