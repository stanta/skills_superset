# Conditional specification patterns

Read only the patterns relevant to the proposed interoperability contract.
These are generic engineering review prompts, not existing or mandatory ERCs.
Do not include a pattern in the specification without a real consumer and scope.

## Token and asset interfaces

Identify what is fungible, distinct, divisible or transferable. Specify supply,
balances, units, rounding, authorization, transfer restrictions, approvals,
mint/burn and events if relevant. Check behavior expected by legacy integrations
and extensions. Distinguish burning supply, transferring to an inaccessible
address and locking; they are not automatically equivalent. Test zero/max values,
self transfer, duplicate operation, failed callback, partial operation and
conservation. For vault/share designs define exchange rate and rounding direction.

## Metadata, claims and attestations

Identify the subject (account, class, token instance, attribute or event) and
schema/version. Define key namespaces, canonical ordering, types, units, missing
values, provenance, update authority, validity and revocation. Distinguish
observed facts, opinions, predictions, collateral or guarantees and derived scores.
Economic cost is not proof of truth. Specify which claim changes state and which
is merely evidence. Do not confuse an immutable historical claim with mutable
current metadata. If a signed or economically committed evaluation targets a
snapshot, bind exact subject, domain, schema, canonical data, time and operation
identifier. Test reordered/duplicate keys, changes to units, version mismatch,
stale state, replay, double counting, revocation and chain reorganization.
For credentials or attestations define issuer trust, consent, disclosure and
revocation, including behavior when data is unavailable.

## Signatures, permissions and wallets

Define signer, domain separation, nonce scope, expiry, authorization, revocation,
contract-wallet verification and relayer semantics when applicable. Distinguish
signature validity from permission or execution success. Consider replay across
chains/contracts/versions, front-running, key rotation and unsupported accounts.
Do not impose a signature scheme not needed for interoperability.

## Multi-party actions, exchange and settlement

Separate discovery, intent, consent, authorization, execution and final
confirmation. Define partial fills, expiration, cancellation, stale quotes,
concurrency, atomicity or explicit intermediate states, accounting and recovery.
A candidate or instruction is not successful execution; an on-chain record does
not automatically prove an off-chain event or legal effect. Define which rules
are normative and which counterparty policies remain local. Standardize the
inputs/outputs and invariants, not a specific optimizer unless interop depends on it.

## Network, execution and RPC changes

Specify exact bytes, lengths, ordering, negotiation, unknown values, message
validation, failure behavior, resource limits and backwards compatibility.
For execution changes define stack/memory/state/gas semantics and exceptional
halts where applicable; for consensus changes define transition and validity
conditions plus test/fork behavior. For RPCs define request/result/error shape,
block tags, reorg behavior, idempotency, unsupported methods and transport
assumptions. Confirm the affected layer and actual client requirements.
