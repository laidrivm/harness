# approval-risk-limit — design

## Context

See `proposal.md` for why. Read on 2027-01-01: the ruleset `main` requires
one approval, dismisses a stale one on push, has
`required_review_thread_resolution: false` and the repository admin role as
its bypass. Of #453 to #492, CodeRabbit rated 26 Minimal, 11 Low and 2
Moderate, and left #472 unrated.

What the keys do is taken from CodeRabbit's
[schema](https://www.coderabbit.ai/integrations/schema.v2.json) and its docs,
[Approval risk limits](https://docs.coderabbit.ai/pr-reviews/approval-risk-limits.md)
and [Automatic Approvals](https://docs.coderabbit.ai/pr-reviews/automatic-approvals.md).

## Decisions

1. **The limit is `low`, inclusive.** Moderate is the first level CodeRabbit
   defines as a material issue to resolve before merging. Above the limit
   the bot withholds its approval and dismisses an earlier one, but never
   requests changes over risk alone.
2. **Findings block from `major`.** The review policy already lets a session
   dismiss a Minor with a reason and puts only a Major or Critical dismissal
   to the user, so the approval now waits on what the user decides. A finding
   with no severity still blocks. The ruleset does not require resolved
   threads, so it does not undo this.
3. **`allow_author_approval: false` reverses `ci-evidence-on-main`**
   (archived 2026-10-29, *An author's own approval*), which kept the default
   for two reasons: no session posts to a pull request, so the threat was not
   seen, and `false` takes the command from the user on pull requests they
   author. The first rested on a prose rule alone, which is too little once
   the approval is what lets an agent merge. The second still holds and is
   accepted: the user keeps the admin bypass, and can resolve threads one by
   one.
4. **A withheld approval is fixed or handed over, never worked around.** The
   doc sends the session to the risk the **Merge Risk** line explains, then
   to a push, since CodeRabbit names no other way to lower a rating, and
   holds those pushes to the review policy's three rounds. What stays above
   Low, or gets no rating, goes to the user. CodeRabbit shows *Automatic
   approval withheld* for a risk limit or an override alone; an open thread
   or a failing check has wording of its own.
5. **The skill's sentences stay true without the keys.** The `coderabbit`
   skill ships to repositories that set none of them, so it says that an open
   thread *can* hold the approval and names the key that decides.
6. **The pin has no fixture tree**, as its neighbours have none: it reads the
   repository's own config through `parsed` and `at`.

## The two unknowns

- **Does the bot read `.coderabbit.yaml` from the pull request's branch?
  Yes, for a trusted one.** Under the default *Configuration source*, Auto, a
  pull request from a branch of this repository, opened by an author with
  write access, is reviewed with its own branch's file
  ([Choose the configuration branch](https://docs.coderabbit.ai/configuration/branch.md)),
  and a change it makes to the risk limits applies to its own review
  (*Approval risk limits*, *Where limits come from*). `allow_author_approval`
  is the exception: the branch cannot turn it back on. Not read: which source
  this repository's CodeRabbit settings name, and whether CodeRabbit counts
  the GitHub App's pull requests as trusted.
- **Is the rating recomputed when threads are resolved with no new commit?
  Open.** The docs say each completed review produces a new rating and that
  lowering one takes a review of a new commit
  ([Merge Risk](https://docs.coderabbit.ai/pr-reviews/merge-risk.md)); no
  page read says what a resolved thread does to it. Hypothesis: nothing, so
  dismissing a Major may leave the rating at Moderate and the merge to the
  user.

## Risks / Trade-offs

- **An agent can loosen the limit in its own pull request**, and the pin with
  it → today the user merges and sees the diff. Before agents merge by
  themselves, the user sets *Configuration source* to *Default branch* and
  turns off *Allow configuration changes from trusted PRs* in CodeRabbit's
  repository settings, or an equivalent gate lands with that work.
- **An `overrides` entry could widen the limit without moving a pinned key**
  → none exists; not pinned.
- **A head CodeRabbit cannot rate gets no approval** (#472 alone of the
  forty) → it goes to the user, who has the bypass.

## At archive

No delta reaches a spec's Purpose. `work-resolve`'s says the bot's approval
"waits on every one of its threads being resolved", which these keys make
false: the archive rewrites that clause by hand to "which an open thread can
hold back", as the archive of `mutation-floor-describes-harness` did its own.
