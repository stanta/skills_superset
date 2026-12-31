# Security review and testing

Use Acton commands documented for the installed version; consult official skills for exact syntax. Existing Blueprint/Sandbox projects can retain their runner. Test real compiled code in an emulator, not only mocks; examine compute/action phases, aborted flag, outgoing messages, bounce behavior, state and balance changes across the complete trace.

| Risk | Required verification |
|---|---|
| Unauthorized operations | Wrong sender, spoofed payload, forged notification, wrong owner/master, unauthorized upgrade/mint/burn |
| External replay | Bad signature, wrong domain/network/contract, expired intent, repeated nonce, malformed payload before accept |
| Async race | Concurrent reserve/withdraw, duplicate/reordered callbacks, delayed success after timeout, concurrent competing operations |
| Partial execution | Compute failure, action failure, ignored send error, bounce, missing bounce, retry after crash, recipient not initialized |
| Fee drain | Underfunded message, repeated invalid calls, reserve depletion, refund loops, fee parameter changes |
| Serialization | Truncation, invalid opcode, excess refs/bits, wrong widths, malformed dictionaries, SDK golden vectors |
| Arithmetic | Zero/negative where invalid, max/min, overflow at serialization, decimals, rounding, dust |
| Storage DoS | Oversized input, dictionary growth, worst-case depth, bounded pagination and cleanup, long inactivity/storage debt |
| Asset conservation | No double credit or double refund, supply conservation including in-flight amounts, fee accounting |
| Upgrade | Unauthorized upgrade, incompatible storage, in-flight operations during migration, rollback/recovery feasibility |
| Standards | Exact wire layout, required getters, response/excess semantics, integration with independent wallets/indexers |

## Test layers
- Unit: pure arithmetic, codecs, state transition helpers and access checks.
- Integration: deployed contract graph, actual messages and full traces; assert balance deltas, phases and state, not just exit code.
- Property/fuzz: generate malformed messages and operation sequences; check conservation, nonnegative balances, authorization, idempotency and terminal-state monotonicity. Use reproducible seeds and retain minimized regressions.
- Mutation: where supported, verify tests fail when authorization, balance or stage checks are removed. Measure coverage but do not use coverage alone as a safety criterion.
- Gas: snapshot costs for important branches and worst valid inputs; set project-specific regression budgets. Test low balances and full storage/action paths.
- Testnet: verify real wallet integration, indexer lag, full trace, retry/recovery and deployed code hash. Never assume emulator equivalence for all network behavior.

## Review procedure
Review changed code against requirements, then independently trace every entry point and every outgoing message. Explicitly consider malicious sender, recipient, user, admin, relayer and indexer. Check TVM integer/storage semantics and actual compiler output where necessary. Use available compatible static/symbolic analyzers; verify language support before running. For high-value contracts require independent human audit and remediation review. Report finding severity, location, scenario, impact, fix and regression evidence. A failed or unavailable tool is not a pass.
