# local-review-loop — approval-risk-limit

## MODIFIED Requirements

### Requirement: The review bot's approval is the pull request's one approval

The harness's `.coderabbit.yaml` SHALL set `reviews.auto_approvals.enabled`
to `true`, so the bot approves a pull request only once it has reviewed the
latest commit with every required thread resolved and no pre-merge check
failing, and that approval is the one the `main` ruleset requires. Under
`reviews.auto_approvals` it SHALL also set `max_merge_risk` to `low`, so the
bot withholds its approval from a head it rates above Low or has not rated;
`min_blocking_severity` to `major`, so a finding graded below Major does not
hold the approval; and `allow_author_approval` to `false`, so a pull
request's author cannot approve it by command. It SHALL
NOT set `reviews.auto_review.drafts` to `true`. A test SHALL pin each of
these, reading them from the config the bot parses, and SHALL fail when it
cannot.

#### Scenario: The config leaves Automatic Approvals off

- **WHEN** `.coderabbit.yaml` sets `reviews.auto_approvals.enabled` to
  anything but `true`, or does not set it, or does not parse, or also sets
  the schema's legacy alias of that key, `reviews.request_changes_workflow`
- **THEN** the test fails, since no approval would come and every agent
  merge would wait on a bypass it does not have

#### Scenario: The config turns draft reviews on

- **WHEN** `.coderabbit.yaml` sets `reviews.auto_review.drafts` to `true`
- **THEN** the test fails, since a draft is pushed to while its work goes
  on and the bot reviews it once it is marked ready

#### Scenario: The config lifts the Merge Risk limit

- **WHEN** `.coderabbit.yaml` sets `reviews.auto_approvals.max_merge_risk` to
  anything but `low`, or does not set it
- **THEN** the test fails, since the bot would approve a head whose risk a
  person should weigh

#### Scenario: The config lets a Minor hold the approval

- **WHEN** `.coderabbit.yaml` sets
  `reviews.auto_approvals.min_blocking_severity` to anything but `major`, or
  does not set it
- **THEN** the test fails, since unset, a dismissed Minor's open thread
  holds the approval until the user resolves it, and at `critical` an open
  Major would not hold it

#### Scenario: The config lets an author approve by command

- **WHEN** `.coderabbit.yaml` sets
  `reviews.auto_approvals.allow_author_approval` to anything but `false`, or
  does not set it, its default being `true`
- **THEN** the test fails, since an agent that opened a pull request could
  approve it with a comment
