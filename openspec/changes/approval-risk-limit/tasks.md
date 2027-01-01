# approval-risk-limit — tasks

One group and one pull request, proposal included, on
`feat/approval-risk-limit`.

## 1. The three limits, their pin and the docs

- [ ] 1.1 Test first: in `bun/review-config.test.ts`, *the bot's approval*,
      one case per key expects `reviews.auto_approvals.max_merge_risk` to be
      `low`, `min_blocking_severity` to be `major` and
      `allow_author_approval` to be `false`, each citing its scenario. Each
      fails against today's config. Then add the keys to `.coderabbit.yaml`
      with a comment saying why, and give the headers of both files the
      limits. Verify: `bun test bun/review-config.test.ts` passes. (Req:
      local-review-loop — The review bot's approval is the pull request's one
      approval)
- [ ] 1.2 In `core/git-and-prs.md`, the bullet on the ruleset `main` says the
      approval needs a Merge Risk of Low or below and no open thread of a
      Major or Critical finding, what to do on a withheld approval, and that
      an author's `@coderabbitai approve` and `resolve` do nothing. In
      `core/skills/coderabbit/SKILL.md`, the two sentences saying every open
      thread holds the approval say that one can, by the config. Verify: `bun
      test` passes, and a grep for the replaced claims finds only the
      `work-resolve` Purpose `design.md` leaves to the archive.
