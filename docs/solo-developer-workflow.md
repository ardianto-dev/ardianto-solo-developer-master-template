# Solo developer workflow

Use a short-lived feature or fix branch from the current main. Define scope and acceptance criteria in an issue or PR when useful. Make focused commits, run existing checks, inspect the complete diff and open a draft PR for unfinished work.

Before marking ready, confirm CI and security checks, resolve review threads, review secrets and dependency changes, and document remaining risks. A solo maintainer performs self-review; do not require a second human approval or treat AI review as independent human approval.

Squash merge only after required checks pass and the maintainer accepts the change. Delete the merged branch. Do not bypass failing checks. Revert through a new PR if a regression occurs.

For high-risk changes involving authentication, sensitive data, destructive migrations or production deployment, record explicit maintainer approval, validation and recovery steps. Avoid extra governance layers for ordinary low-risk changes.

## Ruleset verification

After a successful CI run, configure the required check Validate template files under the default-branch ruleset. Keep zero required approvals, PR-only changes, linear history, deletion and force-push protection. Test that an ordinary passing PR can be merged by the solo maintainer and a failing PR cannot. Review extra approval for unattributed changes if it prevents legitimate solo operation. Administrative changes require maintainer action; do not disable protections to make a check pass.
