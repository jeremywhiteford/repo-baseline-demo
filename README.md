# repo-baseline-demo

This repo is a live example of a [repo-baseline](https://github.com/jeremywhiteford/repo-baseline) run with release v0.3.6. It holds no code.

The [A real run](https://github.com/jeremywhiteford/repo-baseline#a-real-run) section of the repo-baseline README shows each command and its output.

## What the run added

- PR #1 added the template files: the title check, the Dependabot files, the PR template, `CONTRIBUTING.md` and `SECURITY.md`.
- The `baseline` ruleset protects the default branch. Each change goes through a PR, and each PR needs the `Conventional Commits` check.
- The repo allows only squash merge, and GitHub uses the PR title as the commit title.

This README came in through a normal PR, so its history shows the PR flow and the required check.
