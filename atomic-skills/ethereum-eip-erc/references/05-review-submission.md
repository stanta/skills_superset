# Review and submission

## Separate review pass

Start with normative interoperability and risk, then editorial format. Read the
specification as a competing implementer who cannot inspect the author's code.
Classify findings (blocking, major, minor) with exact clause, concrete divergence
or failure, suggested change and test. Check scope, dependencies, compatibility,
security and completeness before optimizing wording. Use
[review report](../assets/review-report.md). A second pass by the same agent is
self-review, not independent review or security audit.

## Mechanical preflight and official verification

Confirm header field order/types, category, number assignment, valid real
discussion, conditional headers, dates, title/description, section order and
presence, CC0, references/links, assets, placeholders, normative words and
consistency. Verify actual dependency existence and status and cross-links.
The syntax checker cannot establish consensus, originality or correct semantics.

Use the current repository eipw configuration and actual CI workflow. Inspect
the installed version and CLI help instead of assuming historical invocations.
The checked ERC CI merges EIPs and ERCs into a shared corpus with eip-N aliases
for references while retaining erc-N source files. Reproduce the applicable
corpus in an isolated worktree or use the official PR CI. Do not blindly copy
workflow cleanup commands or disable a check. Record both repository revisions
and actual commands, exit codes and findings. Also check applicable Markdown,
spelling, links, rendering/site build and code/test steps. When unavailable,
report precisely what remains unrun. Do not substitute a private checker for
eipw or CI.

## Initial submission

Confirm author approval for public material and CC0. Prepare a real discussion
thread and focused PR with problem, scope, alternatives, dependencies, current
tests and open questions. Do not post or open PR without explicit authorization.
The checked templates have no number initially; a checked ERC template still
suggests an eip-draft abbreviation while assigned ERC CI expects erc-N.md.
Recheck live editor guidance for initial filename and repository path. Do not
self-allocate a number or treat a PR number as a proposal number. After assignment
add eip: N, rename to the actual assigned path, update assets and links and rerun
checks. See [discussion/PR template](../assets/discussion-pr.md).

## Maintenance and readiness

Maintain a review log: concern, decision, normative or editorial impact, revision,
test, open dissent. Respect authors and status. For Last Call verify dependencies
and deadline; substantive changes return to Review. Final changes that alter
normative behavior require a new or extending proposal rather than an erratum.
Core adoption/fork decisions are separate from EIP status.

Working draft: unknowns and planned tests are allowed if explicit.
Changes needed: concrete defects and blockers listed.
Prepared submission package: current process verified, required metadata confirmed
(with editor-assigned number pending if initial submission), coherent semantics,
substantive security review, applicable checks executed or explicitly blocked.
Do not label fully ready if essential verification is unavailable. Publication,
Final, client deployment, audit and endorsement are independent outcomes.
