# Melisa contribution: PR workflow quick guide

## Setup
- Star / Fork / Watch the repo on GitHub
- Clone your fork locally
- Add upstream remote:
  - `git remote add upstream https://github.com/adenhq/hive.git`

## Branching
- Create a new branch for every change:
  - `git checkout -b <branch-name>`

## Issues
- Create or find an issue before a code PR.
- Link it in your PR description:
  - `Fixes #<issue_number>`

## Pull Request
- Keep PRs small and focused.
- Include:
  - Summary of changes
  - Why it’s needed
  - How to test