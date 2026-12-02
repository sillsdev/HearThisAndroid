## Prefer Forward-Facing Comments Over Backward-Facing Ones

A code comment or a line of prose documentation earns its place only if it helps someone who reads
it later and never saw this PR. This applies to code comments and to prose docs in the repo —
notably [README.md](../../../README.md) — anywhere a change narrates what this PR did rather than
describing the current state. Before keeping any comment or doc edit you add or change, apply one
test:

**Strip the PR/development context — does it still help?** If it only explains how the code or
doc reached its current state during this PR, cut it. If it points forward — to open work, a
constraint, or rationale that can't be inlined — keep it.

### Backward-facing — cut these

These record development history. They rot the moment the PR merges and mean nothing to a future
reader:

- Jira references for work done *in this PR*: `HT-4214`, `PR #2561`, review-finding IDs like
  `(review comment)`.
- Change narration with no ID at all — "previously", "used to", "the review found", "now returns
  early instead of throwing". This is the most common AI-authored form, and dropping the ticket
  number doesn't make it forward-facing: describe what the code does, not what it stopped doing.
- "Fixes crash found in manual testing", "addressed in review round 2".
- Dated development notes: `found live in testing 2026-07-16`.

The right home for "this change was made because of HT-1234" is the commit message or PR body, not
the source file.

### Forward-facing — keep these

These tell a future maintainer something they still need:

- An **open** `HT-XXXX` Jira issue for follow-up work deliberately *not* done in this PR — best
  written as a TODO naming the open issue, so the ID signals exactly when the code can be cleaned
  up. Either spelling counts; the ticket is what matters, not the token shape:
  ```java
  // TODO(HT-1234): Remove this workaround once the upstream bug is fixed
  // TODO (HT-1234): Remove this workaround once the upstream bug is fixed
  ```
- A prose pointer to where deferred work lives — "until HT-1234 lands", "out of scope; see
  HT-1234" — which is often the only searchable link from the code to the rest of the story.
  Note that HearThis Jira is self-hosted, not the Atlassian-cloud instance the MCP tools reach, so
  neither Claude nor its Jira tools can resolve or look up these IDs directly — treat them as an
  opaque pointer for a human to follow.
- A non-inlinable rationale, e.g. a specific gotcha:
  ```java
  // The device rejects a zero-length clip on purpose; see HT-2196 for the reasoning.
  ```
- A constraint, invariant, or gotcha the code depends on (e.g. Android lifecycle quirks, device
  audio/storage behavior that differs across API levels or OEMs).
- Why the code takes a surprising or non-obvious approach.

An `HT-XXXX` reference is legitimate here — the test is whether it points *forward* (open work or
context that survives the merge), not the mere presence of an ID.

Occasionally a GitHub issue (`#123`) is used instead of a Jira ticket — typically for work handed
to an external "hackathon" team. The same forward/backward test applies either way; GitHub issues
*are* reachable by tooling, unlike the self-hosted Jira IDs above.

### Why this needs a deliberate pass

AI-authored diffs over-produce backward-facing comments and doc edits *systematically*: the failing
test, the review finding, and the ticket in play are exactly what is in the model's context while
the text is written, so it narrates provenance instead of what a maintainer or reader needs. Lint
and the `/code-review` conventions/cleanup angles are nitpick-averse, cover code comments only, and
only surface the pervasive cases, so make this an explicit step of your own:

**Before you treat a change as complete, re-read every comment and doc line you added or changed in
the diff, apply the strip-the-PR-context test to each, and delete the backward-facing ones** —
moving anything still worth saying into the commit message or PR body.

(When you are *reviewing* someone else's diff and the pattern is pervasive, raise it once at the PR
level rather than flagging every site.)
