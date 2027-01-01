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
   doc sends the session to the reason under *Automatic approval withheld*,
   since CodeRabbit puts that heading over more than one: open threads on
   #454 and #470, a changed `reviews.auto_approvals` on #493's head
   `0c3aac3`, whose review read the branch's own file. For the risk limit it
   goes to the risk the **Merge Risk** line explains, then to a
   push, since CodeRabbit names no other way to lower a rating, and holds
   those pushes to the review policy's three rounds. What stays above Low, or
   gets no rating, goes to the user.
5. **The skill's sentences stay true without the keys.** The `coderabbit`
   skill ships to repositories that set none of them, so it says that an open
   thread *can* hold the approval and names the key that decides.
6. **The pin has no fixture tree**, as its neighbours have none: it reads the
   repository's own config through `parsed` and `at`.

## The two unknowns

- **Does the bot read `.coderabbit.yaml` from the pull request's branch?
  Not since 2027-01-01.** Under the default *Configuration source*, Auto, a
  pull request from a branch of this repository, opened by an author with
  write access, is reviewed with its own branch's file
  ([Choose the configuration branch](https://docs.coderabbit.ai/configuration/branch.md)).
  #493's head `0c3aac3` was: its review names the source mode Auto and the
  branch's own file, and the bot withheld its approval because the pull
  request changes `reviews.auto_approvals`. On 2027-01-01 the user set the
  source to *Default branch* and turned off *Allow configuration changes from
  trusted PRs*. The next reviews of #493 and #494 name the source mode
  Default branch and `main`'s file, and the bot approved #493's next head,
  `1dd5672`, which still changes `reviews.auto_approvals`. That is one
  approval of one pull request, and it tightens the limits; none that loosens
  them was seen.
- **Is the rating recomputed when threads are resolved with no new commit?
  Open.** The docs say each completed review produces a new rating and that
  lowering one takes a review of a new commit
  ([Merge Risk](https://docs.coderabbit.ai/pr-reviews/merge-risk.md)); no
  page read says what a resolved thread does to it. Hypothesis: nothing, so
  dismissing a Major may leave the rating at Moderate and the merge to the
  user.

## Risks / Trade-offs

- **A bot that reads the branch's `.coderabbit.yaml` lets an agent change how
  its own pull request is reviewed** → the two settings above have it read
  `main`'s. They live in CodeRabbit's repository settings, so nothing in this
  tree pins them.
- **A pull request that changes these limits can be approved under `main`'s
  current ones**, as #493 was → today the user merges and sees the diff. No
  gate holds one that loosens them, so the work that lets agents merge by
  themselves has to settle who merges it.
- **An `overrides` entry could widen the limit without moving a pinned key**
  → none exists; not pinned.
- **A head CodeRabbit cannot rate gets no approval** (#472 alone of the
  forty) → it goes to the user, who has the bypass.

## At archive

No delta reaches a spec's Purpose. `work-resolve`'s says the bot's approval
"waits on every one of its threads being resolved", which these keys make
false: the archive rewrites that clause by hand to "which an open thread can
hold back", as the archive of `mutation-floor-describes-harness` did its own.
