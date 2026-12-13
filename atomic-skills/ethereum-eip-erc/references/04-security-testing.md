# Security and conformance testing

Choose applicable threats rather than imposing every mechanism on every proposal.
Identify assets, actors, privileges, external dependencies, trust boundaries,
attacker capabilities, assumptions, mitigations and residual risks. A security
section is required; passing tests alone is not an audit.

| Threat class | Questions / conformance examples |
| --- | --- |
| Authorization | Unauthorized caller, delegated/revoked authority, privilege changes, impersonation, signer validation. |
| Replay/domain separation | Same message twice, wrong chain/contract/version/recipient, expired nonce or deadline, relayer substitution. |
| State and accounting | Duplicate execution, invalid transition, partial completion, atomic rollback, conservation/supply, rounding and bounds. |
| External interaction | Reentrancy, callbacks, malicious/returnless tokens, unexpected revert/return, failed external dependencies and ordering. |
| Availability | Unbounded iteration/storage, griefing, expensive calldata, gas exhaustion, adversarial input, failure recovery. |
| Ordering/finality | Front-running, stale state, concurrent updates, reorgs, time assumptions, finality and off-chain indexing. |
| Economic mechanism | Manipulation, Sybil/collusion, oracle bias, flash liquidity, double counting, incentive or solvency failures; quantify if supported. |
| Privacy | Public metadata, linkability, event/data disclosure, proof validity, data availability and deletion assumptions. |
| Compatibility | Unsupported extension, legacy caller, noncompliant peer, malicious implementation, encoding ambiguity. |
| Upgrade/governance | Admin/proxy trust, incompatible upgrades, migration, key loss and change of trust assumptions. |

For each mandatory behavior test ordinary success, boundary values, invalid input,
unauthorized caller, relevant state transitions and failures. Include a negative
case for every important invariant. Specify input, pre-state, execution,
output/post-state, exact errors/events when normative and expected invariants.
Use deterministic vectors, property/fuzz or stateful invariant tests when they
resolve real risk; test multiple independent implementations/clients where
available. Cover error/edge cases and cross-implementation interoperability, not
just the reference contract's happy path. No new normative rules in tests.

For Core/consensus changes use applicable execution-spec/consensus-spec tests,
fork/chain-specific vectors, client agreement, invalid inputs, gas/state rules and
reorg/activation boundaries. For ERCs use existing appropriate Solidity/contract
tooling and consumers, where authorized. Pin revisions and actual tool versions;
include commands and observed output in the verification report. Never deploy a
contract just to demonstrate authoring readiness.

Record separately: planned cases, executed local tests, official CI results,
independent implementations, third-party reviews and unresolved limitations.
Without reproducible evidence, describe work as proposed, not verified.
