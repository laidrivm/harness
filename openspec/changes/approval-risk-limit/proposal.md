# approval-risk-limit

## Why

CodeRabbit's approval is the only one the `main` ruleset requires, and the
aim is that agents merge by themselves. Today the bot approves at any Merge
Risk, Critical included: it approved #464 and #477, both rated Moderate. At
the same time the open thread of a dismissed Minor holds the approval until
the user resolves it by hand. The approval should stop a risky pull request
and wait for nobody over a small one.

## What Changes

- `.coderabbit.yaml` gains three keys under `reviews.auto_approvals`, beside
  `enabled: true` (the user's decision, 2027-01-01):
  - `max_merge_risk: low`: no approval of a head rated above Low, or not
    rated;
  - `min_blocking_severity: major`: a finding graded below Major stays
    visible and no longer holds the approval;
  - `allow_author_approval: false`: a pull request's author can no longer
    approve it, or resolve its threads, with a top-level command.
- `bun/review-config.test.ts` pins the three, read from the config the bot
  parses.
- `core/git-and-prs.md` says when the approval now comes, and what to do when
  the bot withholds it; the `coderabbit` skill stops saying that every open
  thread holds it.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `local-review-loop`: *The review bot's approval is the pull request's one
  approval* also fixes the three limits and their pin.

## Non-goals

- Agents merging by themselves.
- Who resolves the thread of a dismissed finding: still the user.
- `max_security_risk`, which needs CodeRabbit's Advanced plan.
- The `.coderabbit.yaml` of other repositories.

## Impact

- Edited: `.coderabbit.yaml`, `bun/review-config.test.ts`,
  `core/git-and-prs.md`, `core/skills/coderabbit/SKILL.md`.
- Consumers get the doc and the skill on their next bump; both hold for a
  repository whose config sets none of these keys.
