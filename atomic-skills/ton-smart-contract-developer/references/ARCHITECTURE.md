# Architecture and protocol design

## Minimal design
Start with one contract if state and transaction costs fit; split by ownership or workload only when justified. TON sharding can favor per-user wallets/items and deterministic child addresses, but each split introduces messaging, extra fees and recovery obligations. Compute address from exact StateInit code/data and workchain; verify expected sender against trusted derivation or registered binding. Address display flags are not identity or network proof. Record code hash and initialization schema.

Use typed Tolk structures and explicit widths. Cells hold at most 1023 bits and four references; account for cell depth, dictionary cost and serialization bounds. Version storage/message schemas when compatibility requires it. Document opcodes, field order, signedness, optional refs and limits; maintain golden BoC vectors across contract and SDK. Avoid accepting arbitrary cells as executable instructions. Validate consumed fields and decide deliberately whether trailing data is permitted.

## Asynchronous protocol template
For every operation define: initiator, authorized counterparties, operation ID and domain, asset/amount, expected state version, deadline, fee budget, expected responses, retry/reconciliation authority, and terminal outcomes.

Example logical states: proposed -> reserved -> dispatched -> confirmed -> settled; alternative failure states: rejected, recovery-required, cancelled. This is a design sketch, not a universal implementation. Reserve before dispatch, finalize only on authenticated evidence of the required effect, and compensate only when it is safe to do so. A timeout alone does not establish that the receiver failed: a delayed success may still arrive. Prevent release/re-spend while outcome is uncertain; reconcile against authoritative state or use a protocol that makes late execution impossible. Make terminal transitions monotonic and retries idempotent. Scope operation IDs to sender and protocol context; bound replay records with a safe expiry policy.

For financial state define conservation across settled, available, reserved and in-flight assets. Include fees separately. For distributed state define an invariant over all contracts and pending messages, not only one account. Design partial success and compensation, not imaginary cross-contract atomicity. A centralized coordinator is not mandatory; use one only when justified by trust/availability assumptions.

## Fee and storage worksheet
For each message branch list incoming value, pre-existing reserve, storage debt, worst-case compute/action/forward costs, outgoing values, refund policy and failure behavior. Check send-mode combinations against upstream definitions: base 0 ordinary, 64 carry remaining incoming value, 128 carry remaining balance; flags such as 1, 2, 16, 32 have specific semantics and interactions. In particular +2 suppresses certain action errors and +16 does not override that behavior. Use reserve actions carefully; check order and reserve mode. Never assume a fixed fee is permanently sufficient. Test under changed fee configuration where feasible.

## Asset integration
Jetton master and per-owner wallets have separate roles. Validate trusted master identity, wallet derivation or discovery, owner and actual sender. Incoming transfer notification is not emitted for every possible transfer; design handling according to TEP-74 and supported wallet behavior. Check amount, forward payload, query ID and operation context, and handle excesses as specified. Do not mistake attached TON for Jetton amount. Test fake master/wallet, fake notification, zero forward value, burn/mint authorization and supply/balance invariants. For NFTs verify collection/item identity and ownership semantics; royalty metadata is not universal enforcement of payment.

## Off-chain integration
Use canonical SDK codecs and bigint. Treat indexers as read projections; verify network, address, code identity and authoritative chain evidence before privileged actions. Track whole traces, message hashes and account transaction IDs; deduplicate events and reconcile after outages. Define finality policy and account for indexing delays. Avoid raw PII, invoice contents, keys and sensitive metadata in public cells. TON Connect user approval and wallet submission do not establish application-level settlement success.
