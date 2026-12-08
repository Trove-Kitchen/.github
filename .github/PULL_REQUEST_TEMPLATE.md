## Base / head SHA

- Base: `<branch>` @ `<sha>`
- Head: `<sha>`

## What changed

<!-- Short plain-words summary of the change and why. -->

## How it was tested

<!-- Full suite and typecheck: command plus counts (passed / failed / skipped). List any failure and whether it also fails on the base branch. -->

- Full suite: `<command>` → `<passed> passed, <failed> failed`
- Typecheck: `<command>` → `<result>`

## Broken-build controls

<!-- One row per guard. Break or remove the guard, run the test, capture the command and failing output, then restore it. A test that still passes with its guard removed does not count. -->

| Test | what I broke | command | failing result |
| --- | --- | --- | --- |
|  |  |  |  |

Passing run beside the controls: `<command>` → `<counts>`

## Checklist

- [ ] Every guard has a test that fails when the guard is removed, with broken-build controls recorded above
- [ ] Unhappy paths tested (limits, invalid input, service can't start, cleanup throws); nothing left half-done on refusal
- [ ] Every check that can refuse runs before anything destructive, or it is one transaction
- [ ] No check-then-act: atomic conditional claims used instead
- [ ] One documented lock order; every row the decision reads is locked
- [ ] Interleaving tests for each race fixed
- [ ] Nothing a person types into a secret field is persisted (saved state, logs, analytics, database)
- [ ] Notifications, services and listeners survive a double start or restart
- [ ] No silent failures: dropped input or actions show a short plain-words message
- [ ] Automated review comments (Codex, Bugbot) checked; only verified bugs fixed, the rest answered with reasons
- [ ] Self-reviewed against the code quality bar and this repo's own rules
- [ ] This description is current (base/head SHA, no stale "do not merge" or "stacked on" text)
- [ ] Commits follow the owner's authorship rules
