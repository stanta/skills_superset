# Process and classification

EIP means Ethereum Improvement Proposal; ERC means Ethereum Request for Comments.
Read current EIP-1 and target repository policy (see [sources](../SOURCES.md)).
The repository split did not create an independent ERC governance process.

| Scope | Type/category | Repository |
| --- | --- | --- |
| Application interfaces, tokens, wallet interoperability | Standards Track / ERC | ethereum/ERCs |
| Consensus or execution rules, core developer matters | Standards Track / Core | ethereum/EIPs |
| Peer-to-peer protocol | Standards Track / Networking | ethereum/EIPs |
| Ethereum interfaces, common RPC/ABI/language conventions | Standards Track / Interface | ethereum/EIPs |
| Ethereum process | Meta (no category) | ethereum/EIPs |
| Informational material | Informational (no category) | ethereum/EIPs |
| Internal product/SDK implementation | Normally not a proposal | Consuming project |

Check actual category; for example EIP-712 is Interface, even though applications
use it. Do not classify all smart-contract-adjacent proposals as ERC.

## Lifecycle snapshot (recheck before any transition)

- Idea: exploratory, not yet tracked as a formal proposal.
- Draft: first formally tracked stage. A local file with status Draft does not
  mean it has been published.
- Review: author requests peer review.
- Last Call: stabilized specification, real last-call-deadline, typically at least
  14 days; substantive normative changes return to Review.
- Final: stable normative content, only non-semantic corrections.
- Stagnant: applicable inactive Draft/Review/Last Call, normally after six months;
  revival follows the process.
- Withdrawn: author withdrawal; do not revive the same number.
- Living: special continuously updated document, not a shortcut around Final.

Verify current transition requirements, dependency maturity, authority and deadlines.
Do not independently set status, change authors, or allocate a proposal number.

## Community work

EIP-1 calls for early community feedback. Repository READMEs expect substantive
discussion on Ethereum Magicians or Ethereum Research; the checked ERC lint
specifically requires a canonical Ethereum Magicians topic for discussions-to.
A PR is not a replacement for a durable discussion. Prepare the message if no
thread exists; leave the real URL missing. Seek feedback from actual implementers
and preserve meaningful objections, responses and remaining disagreements.
Silence does not establish consensus.

For Core work coordinate with affected execution/consensus client teams and the
applicable AllCoreDevs process. Test consensus changes and confirm current
implementation requirements before Final. Final does not imply network activation;
fork selection and activation are separate. Do not add activation parameters to a
regular proposal merely to make it look complete.

EIP-5069 distinguishes editorial publication from endorsement. A published proposal
or passing CI does not guarantee correctness, audit, adoption or inclusion in a
network upgrade. Respect author approval and the restrictions on Final semantics.

## Conflicting sources

Use EIP-1 and relevant Meta EIPs for process, current target template/config/CI
for mechanically accepted format. Record both versions and the discrepancy.
If only format differs, follow the current checked target format and disclose it.
If rules conflict substantively, mark the unresolved issue for editorial guidance,
continue unaffected work and do not weaken lint. See the discrepancy register in
[SOURCES.md](../SOURCES.md).
