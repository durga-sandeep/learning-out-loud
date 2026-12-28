# Status

Last updated: 2026-12-28

## Where things stand

The repo and tooling are set up. The 365-day count has not started; day 1 begins with the first log entry.

## Done

- Repo created with its layout, rules for AI agents (`AGENTS.md`) and the first topic folder.
- Terminal-Bench 2 runner (Harbor 0.31.0) installed on the working machine.
- Sanity check passed: the benchmark's reference solutions scored 1.0 on 3 of 3 tasks. This checks the setup only. No model has been run yet.
- Model API keys are in place on the working machine, outside git.

## Next

1. Agree the plan for topic 01 as a list of questions to understand, in order. A draft exists but is not yet agreed, so `topics/01-harness-overfitting/README.md` still shows the first version.
2. Write the first log entry and start the day count.

## Open questions

- Which model and harness to use for the first real run, and how much to spend on it.
- Whether the post-writing assistant can push to `posts/` directly or drafts are pasted in.

## Known limits

- The working machine can run only about two benchmark tasks at a time, because of a Docker network limit shared with other work on it.
