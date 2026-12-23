Task 8 - Git Hooks
==================

pre-commit: blocks staged files containing debug statements such as
pdb.set_trace(), breakpoint(), console.log(...) or a print statement used for
debugging.
commit-msg: requires the commit subject to be at least 10 characters.

Post-receive (conceptual): on a self-hosted Git server, a post-receive hook runs
after a push to trigger builds, tests or deployments. GitHub provides the same
capability through GitHub Actions workflows triggered by push/pull_request events.
