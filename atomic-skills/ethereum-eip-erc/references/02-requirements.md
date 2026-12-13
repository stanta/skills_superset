# Document requirements

Treat this as a dated snapshot (2026-12-13); check EIP-1 and target CI before
submission. OFFICIAL = process rule; CI = enforced mechanical rule;
RECOMMENDATION = engineering advice; LOCAL GATE = this workflow's readiness bar.

## Preamble

Use RFC-822-like single-line key/value fields between delimiter lines, not arbitrary
YAML lists or block scalars. Preserve the current prescribed field order and omit
inapplicable optional fields.

| Field in order | Rule |
| --- | --- |
| eip | OFFICIAL: editor-assigned number, even for an ERC; omit from unnumbered working draft, never substitute 0 or PR number. CI for assigned documents requires numeric value and matching filename. |
| title | OFFICIAL: short phrase, at most 44 characters; title case. CI snapshot: min 2, no colon or standard-derived wording; no own number. |
| description | OFFICIAL: short sentence, at most 140 characters, sentence case. CI snapshot: min 2, no colon or standard-derived wording; no own number. |
| author | Confirmed authors, at least one with a GitHub username; follow current EIP-1 syntax. Do not infer identity or authorship. |
| discussions-to | Real durable discussion URL. Checked ERC CI requires a canonical Ethereum Magicians topic URL (scheme, topic slug and numeric ID; no fragment or trailing slash). |
| status | Current EIP-1 status; Draft in working template is not publication. |
| last-call-deadline | Required for Last Call; ISO date, no invented deadline. |
| type | Standards Track, Meta, Informational; ERC CI requires Standards Track. |
| category | Required only for Standards Track: Core, Networking, Interface, ERC; ERC CI requires ERC. |
| created | ISO YYYY-MM-DD. Check editor practice for assignment date versus template creation date; do not reset on routine edits. |
| requires | Comma-separated assigned numeric IDs for actual technical/normative dependencies; no self/cycles. Check title/description and specification references against current lint and dependency maturity. |
| withdrawal-reason | Required for Withdrawn; otherwise omit. |

## Ordered sections

| H2 section | Requirement |
| --- | --- |
| Abstract | Required; concise technical summary. |
| Motivation | Optional if obvious; explain nontrivial problem, not solution detail. |
| Specification | Required; syntax and semantics sufficient for competing implementations. |
| Rationale | Required; alternatives, related work, tradeoffs, dissent. |
| Backwards Compatibility | Required if incompatible; recommend explicit analysis otherwise. |
| Test Cases | Required for consensus changes, optional for non-Core; recommended for any interoperable behavior. |
| Reference Implementation | Optional section; illustrative implementation cannot substitute for Specification. |
| Security Considerations | Required; adequate analysis for Final. |
| Copyright | Required; verify exact CC0 waiver/link against current template and lint. |

First H2 is Abstract; use H3/H4 for subdivisions. No redundant H1.
Some placeholders may be accepted in initial Draft (current templates allow
incomplete Rationale or Security Considerations); this is not a basis for a
review-ready document. Our LOCAL GATE requires substantive sections, resolved
placeholders and verified metadata before declaring readiness.

## Language, citations and assets

Use BCP 14 (RFC 2119 and RFC 8174) definitions when employing normative terms.
Uppercase normative keywords belong in Specification per contribution guidance;
use MUST for mandatory behavior, SHOULD for a justified recommendation with
possible exceptions, MAY for an option. Avoid vague adjectives, marketing,
unbounded quantifiers, ambiguous pronouns and unstated defaults. Label examples
non-normative; never introduce requirements only in examples, tests or code.
Use English headings, straight quotes, appropriate casing and language-version
information for code. Use code backticks for code, not proposal references.

Refer to other proposals with their exact EIP-N/ERC-N identifiers and required
relative links; verify the first reference, spelling and status checks. Put large
test vectors, code or diagrams in the assigned proposal's assets directory with
repo-relative paths. Do not assume arbitrary external links are allowed;
recheck EIP-1, EIP-5757 and the target allowlist/citation rules. Use pinned
revisions for permitted sources. Check copyright and permission before copying
material. Prefer SVG or PNG with accessible labels and light/dark legibility.
The skill source ledger is not a list of allowed outbound links in a proposal.
