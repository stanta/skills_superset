# Sources and provenance

Research snapshot: 2026-12-13. This is a project-neutral adaptation of an
earlier authoring workflow; it does not contain project data or private proposal
content. Recheck live process and target CI at use time.

| Primary source | Purpose |
| --- | --- |
| [EIP-1](https://eips.ethereum.org/EIPS/eip-1) | Governing process, categories, lifecycle, sections, preamble, references and CC0 |
| [EIPs README](https://github.com/ethereum/EIPs/blob/master/README.md) | Repository routing and discussion |
| [ERCs README](https://github.com/ethereum/ERCs/blob/master/README.md) | Separate ERC repository; EIP-1 applies |
| [EIP template](https://github.com/ethereum/EIPs/blob/master/eip-template.md) | Working draft template |
| [ERC template](https://github.com/ethereum/ERCs/blob/master/erc-template.md) | Working ERC template |
| [EIPs CONTRIBUTING](https://github.com/ethereum/EIPs/blob/master/CONTRIBUTING.md) | Style, author/editor responsibility, focused changes |
| [ERC eipw config](https://github.com/ethereum/ERCs/blob/master/config/eipw.toml) | Concrete lint behavior |
| [ERC CI](https://github.com/ethereum/ERCs/blob/master/.github/workflows/ci.yml) | Combined corpus and automation |
| [eipw](https://github.com/ethereum/eipw) | Official validator tooling |
| [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) | BCP 14 normative vocabulary |
| [EIP-5069](https://eips.ethereum.org/EIPS/eip-5069) | Editor responsibilities, publication vs endorsement |
| [EIP-5757](https://eips.ethereum.org/EIPS/eip-5757) | External resource process |
| [ERC-4626](https://eips.ethereum.org/EIPS/eip-4626) | Example of observable units/rounding semantics |
| [EIP-712](https://eips.ethereum.org/EIPS/eip-712) | Typed signing, Interface category, replay limitations |
| [Solidity security guidance](https://docs.soliditylang.org/en/latest/security-considerations.html) | Contract threat classes; moving URL, not compiler recommendation |
| [Agent Skills specification](https://agentskills.io/specification) | Portable structure and progressive disclosure |

## Recorded Git blob SHA identities (not checkout commit IDs)

These identify reviewed content from the initial research, not a claim that the
current upstream branch remains identical. Obtain commit IDs separately for checkout.
No complete upstream template or implementation was vendored.

| File | Blob SHA |
| --- | --- |
| EIPs/EIPS/eip-1.md | 6c445fdb3e1cd9739817f8bf25a15dc8a1361158 |
| ERCs/README.md | f27235fd98471578111bccf07c16e4727afb1848 |
| EIPs/eip-template.md | 4a1806af82842140caa5198ed1d93c300e567e64 |
| ERCs/erc-template.md | 4f57a9d07f0677d461e57967e5d4567f9ac811d0 |
| EIPs/CONTRIBUTING.md | c80b2da65a5386db5ecae58da10658d661036962 |
| ERCs/config/eipw.toml | b63862d22b2b54de022841238f08c1f9d393173a |
| ERCs/.github/workflows/ci.yml | 1fb1d1574ab57f80d4d00cfa1d84cee3757f0373 |

EIP-1 process was researched from its published page; the lint configuration
inspection omitted the middle of the embedded JSON schema. Not all upstream
workflows were inspected. Links and rules in this skill must not be blindly
copied into a proposal.

## Known discrepancies

| Topic | Observed snapshot | Action |
| --- | --- | --- |
| CC0 | EIP-1 showed /LICENSE; templates and checked ERC lint required ../LICENSE.md | Verify target and use current mechanical format; record discrepancy. |
| Number | Templates omit eip; assigned-file lint requires it | Do not self-allocate; distinguish initial draft from assigned file. |
| ERC filename | Template suggested eip-draft abbreviation; assigned CI expects erc-N.md | Follow live editor instructions for initial submission. |
| requires | Template focuses on Specification references; EIP-1 on actual dependencies; CI also checks title/description | Identify real dependencies plus applicable lint requirements. |
| Discussion | README allows preliminary Magicians/Research discussion; checked ERC lint requires Magicians topic | Distinguish discussion venue and metadata format. |
| Cross-repo links | ERC source erc-N, combined CI corpus eip-N aliases | Reproduce target CI corpus instead of blindly changing links. |
| Old Final documents | May predate current formatting rules | Use as semantic examples, not current style templates. |

## Repository practices applied

[agent-skill-development](../agent-skill-development/SKILL.md) for discovery,
portability and evaluation; [design-minimal-architecture](../design-minimal-architecture/SKILL.md)
for minimal sufficient standard boundaries;
[multi-step-reasoning](../multi-step-reasoning/SKILL.md) for verifiable
intermediate artifacts, not a mandatory DSPy runtime. No model performance claims.
The EIP copyright waiver is for submitted proposal text, not a blanket grant
to relicense all third-party material or the skill repository.
