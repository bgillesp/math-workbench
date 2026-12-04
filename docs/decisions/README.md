# Architecture Decision Records

These documents record high-level decisions with a significant impact on downstream work. Such
decisions call for careful consideration, and the thought process and outcome of such decisions is
recorded in an Architecture Decision Record, or ADR. The ADRs here are the decisions currently in
force over the system design. A decision is changed by a new ADR, or retired by deleting its ADR,
and git history keeps retired ADRs. A human developer approves an ADR in its PR. A rejected proposal
isn't merged, since its closed PR is the record. An approved ADR's decision isn't rewritten, though
typos and links can be fixed.

Examples of such decisions are the wire type system and serialization versioning. A question that's
still open stays in an issue until it's decided, and a choice that's local or easy to reverse is
explained in the PR that makes it.

Each ADR is a file in `docs/decisions/` named like `0003-short-title.md`, with the id `ADR-0003`.
Numbers aren't reused, so a new ADR takes the next number after the highest in git history, as
`git log --format= --name-only -- 'docs/decisions/[0-9]*' | sort | tail -1` shows. Two branches that
each add an ADR can take the same number, and the second to merge renumbers its ADR by hand.

An ADR that replaces earlier ones deletes them, names them in its `Supersedes:` line, and restates
whatever still holds from them, so the current decision can be read from one document. An ADR
retired without a replacement is deleted in a PR that says why. To write an ADR, copy the
[template](TEMPLATE.md).

Docs link the ADRs they rest on, so the link check flags a reference to an ADR once it's deleted.
Elsewhere, as in commit messages, PRs, and `Supersedes:` lines, ADRs are cited by id. No other
tooling checks ADRs, so these conventions are kept by hand.
