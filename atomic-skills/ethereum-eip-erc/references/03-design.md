# Prior art and minimal normative design

## Research evidence and decision

Search the official indexes and both source repositories, including active and
inactive drafts, open PRs and forum threads. Search synonyms, old names, related
protocols and existing deployed implementations. Open full closest specifications;
record date, version/status, exact clause, overlap, gap, dependencies, alternatives
and any limitations of search. Distinguish feature existence from adoption.
Do not claim patent novelty or uniqueness solely from a search result.

Describe at least one concrete interaction between independently implemented
consumers. Consider existing standard as-is, compatible extension, and new
proposal. Stop at the smallest option meeting the complete current contract.
For a new document explain which semantics are missing rather than rebranding an
existing mechanism. One coherent idea is a guideline, not one method per ERC.
Split only if independent usefulness, adoption or compatibility earns the added
dependency. Do not standardize implementation details without a demonstrated
interop need. Document dependency edges and check cycles/status.

## Specification contract

Define the externally observable behavior and permitted variation.

| Concern | Questions |
| --- | --- |
| Objects and identity | Which chain, contract, object, version or namespace identifies a subject? What is unique and stable? |
| Types and values | ABI/data types, signedness, bounds, units, precision, rounding, encoding, ordering, absent/unknown versus zero, malformed inputs. |
| Operations | Signature and result, visibility, actor, authorization, preconditions, postconditions, storage-visible state, events and failures. |
| State | Initial and terminal states, allowed transitions, atomicity, time/expiry, partial operations, cancellation, repeat/retry, concurrency. |
| Compatibility | Existing interface/selector/event behavior, legacy clients, optional capabilities, unsupported methods, upgrades and migration. |
| Trust | Off-chain authority, signatures, proofs, relayers, external contracts, oracles, configuration and source of truth. |
| Resource limits | Bounded gas/storage/iteration, safe pagination if needed, realistic implementation constraints. |

For a contract interface define ABI precisely (selectors, argument and return types,
indexed event fields, required failure behavior). If using ERC-165 or another
discovery mechanism specify its actual applicability, interface IDs and version
semantics; do not prescribe it indiscriminately. If errors may vary, explicitly
define what clients can rely on. Specify event observability separately from
storage and finality. For signatures define exact domain, message, nonce,
deadline, signer and validation/failure behavior. Do not assume EIP-712 by itself
prevents replay. For protocol changes specify affected state transition, fork
scope, peer/RPC encoding or opcode semantics as applicable.

Use a small requirement-to-test matrix: ID, normative clause, observable
behavior, positive/negative/boundary test, invariant/risk, evidence. IDs can
remain in working notes; do not introduce new requirements in tests.
If two independent implementers could choose different externally observable
results, resolve the ambiguity or explicitly permit that variation.

## Backwards compatibility

Compare current consumers with new behavior: ABI and wire/data format, interface
discovery, event indexing, storage/upgrade assumptions, error handling, units,
transaction semantics and authorization. Show an old/new compatibility matrix,
migration and fallback, and known incompatible cases with severity. A new
interface does not automatically make the underlying behavior compatible.
Do not prescribe storage layout, proxy architecture, privileged roles or a
particular library except where required for interoperability. Explain the
reason and alternative if imposing one is necessary.

A reference implementation should be small, traceable to prose, and independently
replaceable. Pin actual compiler/test versions when running examples. Separate
off-chain algorithms and product policies from the normative public contract
unless their exact behavior is needed for interoperability.
