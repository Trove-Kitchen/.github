# AGENTS.md: the code quality bar for coding agents

Instructions for every coding agent working in this account's repositories. The same rules are in [CONTRIBUTING.md](CONTRIBUTING.md). Put them in every brief you write for another coding agent, follow them yourself, and check them before you hand a pull request to a human reviewer. A change is not ready for review until everything below is true.

## 1. Every guard has a test that fails without it

- For each check, condition, lock or branch the change adds or relies on, there is a test that fails when that guard is removed.
- Prove it with a broken-build control: temporarily break or remove the guard, run the test, capture the exact command and the failing output, then restore the guard and run the test again to see it pass.
- Record the controls in the pull request description as a table: **Test | what I broke | command | failing result**. Put the passing run (command plus counts) beside it.
- A test that still passes with its guard removed does not count. Fix the test.

## 2. Test the unhappy paths, not just the happy one

- Cover every refusal or failure the code can hit, such as limits, invalid input, a service that can't start, or a close or cleanup that throws.
- Assert that nothing was left half-done: earlier state stays untouched and nothing is left orphaned.
- Run every check that can refuse before any step that destroys or replaces existing work, or make the whole thing one transaction.

## 3. Concurrency and timing

- Look for check-then-act across two steps or transactions. Replace it with an atomic conditional claim, such as `UPDATE ... WHERE <conditions> RETURNING`, and act only if the claim won.
- Lock rows in one documented order everywhere they are taken together, to avoid deadlocks. Lock every row whose state the decision reads.
- Write at least one interleaving test for each race you fixed (two clients or transactions, two starts, two taps) when feasible.

## 4. Platform state and secrets

- Never persist what a person types into a secret field: not in saveable state, saved-instance bundles, logs, analytics or database columns.
- Notifications, background services and listeners must survive being started twice or restarted.
- Never fail silently. If input or an action is dropped, the person sees a short message in plain words.

## 5. Self-review before a human sees it

- Read the diff against this list and against the repository's own review rules (CONTRIBUTING, AGENTS.md, any rules doc).
- Keep the pull request description current. It states the base and head SHA, what changed, how it was tested and the control table, with no stale "do not merge" or "stacked on" text.
- Check automated review comments (Codex, Bugbot and the like). Fix only verified bugs and answer the rest with reasons.
- Run the full test suite and the typecheck and report the counts. List any failure and whether it also fails on the base branch.

## 6. Authorship

- Follow the owner's authorship rules for commits, such as a required commit author and no bot co-authors, and the owner's rules on who pushes.
